# 记录SAMap的基本原理和用法，是个python包
## 首先需要七鳃鳗和其他物种比如人、鼠、斑马鱼等的基因组及其注释以及对应的.h5ad文件，一行是一个细胞，一列是一个基因。某个格子的 8 表示这个细胞里，该基因检测到了 8 个去重后的 UMI。SAMap 在这里回答两个不同的问题。比较两行，是问两个细胞像不像。比较两列，是问一对候选基因是否在对应的细胞里一起高、一起低。 它交替做这两件事。
### 1. 两个细胞的表达模式，怎么算“像”？
#### SAMap 3.0.1 直接读入原始计数时，会在每个物种内部用细胞总 UMI 的中位数做归一化，再取 log₂(1+x)。一个细胞的所有的UMI加起来，所有的细胞的总UMI值取中位数，每个细胞的总UMI除以这个中位数就是缩放倍数，一个细胞的每一个基因对应的UMI都乘以这个缩放倍数，此时会保留一个细胞间的基因的表达倍数关系，但是因为不同细胞的UMI表达差距很大，为了使得大的UMI在后续的分析中不掩盖其他基因的信号，做一个取对数log2(x+1)，x是缩放后的UMI值。归一化的目的是让总 UMI 不同的细胞能放在同一个尺度上比较。
#### 然后对两个物种，比如人和七鳃鳗有两个相同基因，计算两个向量的余弦相似度来衡量两个基因是否相似。如果不是一对一的基因关系，就需要蛋白序列比对来提供权重把多的那个换算成1个那个的表达量。其实就是根据蛋白序列输出的权重，比如斑马鱼基因Z1对应两个七鳃鳗基因L1 L2，权重分别是0.75，0.25，那么转化就是0.75*L1的UMI+0.25*L2的UMI，这样就得到了换算后的Z1对应的七鳃鳗的UMI，这样就是斑马鱼细胞但是对应的七鳃鳗的基因表达量。反过来也是如此。这样的话就可以得到一个七鳃鳗基因分别在七鳃鳗和斑马鱼中的UMI表达量，以及斑马鱼基因在七鳃鳗和斑马鱼细胞中的UMI表达量，有潜在联系的斑马鱼基因和七鳃鳗基因就可以计算余弦相似度，作为这一对基因更新后的权重（只保留正向，负向记为0）。通过这次的权重更新再次计算UMI表达量，然后计算两个细胞之间的余弦相似度，此时就知道哪两个细胞比较相似了。SAMap 还会多做一步。它保留每个细胞排名靠前的几个候选近邻，然后反过来查：`Z-a` 找到的七鳃鳗近邻里，有没有 L-A 附近的细胞？如果两个方向都得到局部邻域的支持，这条连接才会进入这一轮的细胞图。一个细胞可以同时和对方物种的多个细胞建立连接。
#### 自己做七鳃鳗和斑马鱼的pairwise SAMap
##### 1、先构建七鳃鳗的蛋白库
```
gffread /tmpdata/YangWenyan/yang-v2/reference/latest_v4.3.6/Yang-v2.annotation.v4.3.6.full.cellranger01.gtf \
  -g /tmpdata/YangWenyan/yang-v2/reference/yang-v2.polish.fa \
  -y fasta/Lr_all_transcripts.pep.faa
```

##### 2、先用diamond或者blast对两个物种的蛋白库做双向序列比对
```
(
  set -e

  DIAMOND=../env/bin/diamond
  if [ ! -x "$DIAMOND" ]; then
    DIAMOND=diamond
  fi
  "$DIAMOND" version

  mkdir -p diamond_work maps_p30/lrdr

  # 沿用原报告的处理方式，在工作副本中将蛋白序列里的 . 替换成 X
  # FASTA 表头保持原样，后面仍能按基因 ID 对接
  sed '/^>/!s/\./X/g' data/lamprey.proteome.fa > diamond_work/lamprey.fa
  sed '/^>/!s/\./X/g' data/zebrafish.proteome.fa > diamond_work/zebrafish.fa

  # 各建一个数据库
  "$DIAMOND" makedb --in diamond_work/lamprey.fa --db diamond_work/lamprey
  "$DIAMOND" makedb --in diamond_work/zebrafish.fa --db diamond_work/zebrafish

  # 七鳃鳗查斑马鱼
  "$DIAMOND" blastp \
    --query diamond_work/lamprey.fa \
    --db diamond_work/zebrafish \
    --out maps_p30/lrdr/lr_to_dr.txt \
    --outfmt 6 --sensitive --id 30 --evalue 1e-6 \
    --max-target-seqs 500 --threads 32

  # 斑马鱼查七鳃鳗
  "$DIAMOND" blastp \
    --query diamond_work/zebrafish.fa \
    --db diamond_work/lamprey \
    --out maps_p30/lrdr/dr_to_lr.txt \
    --outfmt 6 --sensitive --id 30 --evalue 1e-6 \
    --max-target-seqs 500 --threads 32
)

# 运行之后查看结果
wc -l maps_p30/lrdr/{lr_to_dr,dr_to_lr}.txt

awk -F '\t' 'FNR==1 {
  print FILENAME, "列数=" NF, "查询=" $1, "目标=" $2,
        "一致性=" $3 "%", "E-value=" $11, "bit score=" $12
}' maps_p30/lrdr/{lr_to_dr,dr_to_lr}.txt
# 因为每个文件的第一行不是一样的marker，也就是说lrtodr的第一对不是drtolr的第一对，来找lrtodr的第一对是否能找到反向最佳对应
awk -F '\t' '
$1 == "arhgap20" && $2 == "1700006A11RIK-like" {
    print "找到反向命中:", $1, "→", $2, "E-value=" $11, "bit score=" $12
    found = 1
}
END {
    if (!found) print "反向结果表里没有这对基因的匹配记录"
}' maps_p30/lrdr/dr_to_lr.txt
```

##### 3、用samap先检查，看是否表达矩阵能够联系上候选基因图
```
../env/bin/python - <<'PY'
import anndata as ad
import numpy as np
from samap.core.homology import _calculate_blast_graph, _filter_gnnm

graph, genes, _ = _calculate_blast_graph(
    ["lr", "dr"],
    f_maps="maps_p30/",
    eval_thr=1e-6,
    reciprocate=True,
)# 用双向比对最佳的bitscore的均值作为初始边权
filtered = _filter_gnnm(graph, thr=0.25)# 设置阈值为最强初始边权重的0.25，只有超过阈值的才会考虑

print("双向命中的候选基因对:", graph.nnz // 2)
print("相对边权筛选后的基因对:", filtered.nnz // 2)

indices = {}
for sid, path in [
    ("lr", "data/lamprey.h5ad"),
    ("dr", "data/zebrafish.h5ad"),
]:
    data = ad.read_h5ad(path, backed="r")
    expression_ids = {f"{sid}_{gene}" for gene in data.var_names}# 看表达矩阵中的基因名字前加上lr-前缀之后是否在图矩阵中出现，出现就记住索引
    indices[sid] = np.array(
        [i for i, gene in enumerate(genes) if gene in expression_ids],
        dtype=int,
    )
    data.file.close()

usable = filtered[indices["lr"], :][:, indices["dr"]].tocsr()
print("两端都能接到表达矩阵的基因对:", usable.nnz)
print("其中有连接的七鳃鳗基因:", np.count_nonzero(usable.getnnz(axis=1)))
print("其中有连接的斑马鱼基因:", np.count_nonzero(usable.getnnz(axis=0)))
PY
```

##### 4、samap
```
mkdir -p results

cat > 02_run_samap.py <<'PY'
from samap import SAMAP
from samap.analysis import get_mapping_scores

print("读取两份 h5ad，进行物种内预处理（归一化、PCA、物种内近邻）并从map30读取比对结果构建初始基因图", flush=True)
sm = SAMAP(
    sams={
        "lr": "data/lamprey.h5ad",
        "dr": "data/zebrafish.h5ad",
    },
    f_maps="maps_p30/",
    eval_thr=1e-6,
    backend="cpu",
    save_processed=False,
)

print("开始三轮跨物种对齐，每个细胞搜索最近的20个细胞", flush=True)
joint = sm.run(
    n_iterations=3,
    cross_species_k=20,
    ncpus=64,
    umap=True,
)
adata = joint.adata

# 把两边原有的 celltype 标签整理到联合对象的同一列，供后面画图
adata.obs["celltype"] = "Unassigned"
for sid in ("lr", "dr"):
    mask = adata.obs["species"] == sid
    labels = sm.sams[sid].adata.obs["celltype"]
    adata.obs.loc[mask, "celltype"] = (
        labels.reindex(adata.obs_names[mask]).astype(str).to_numpy()
    )

adata.write_h5ad("results/lr_dr_samap.h5ad")

# 细胞图已经算完，现在按两边的 celltype 汇总
_, scores = get_mapping_scores(
    sm,
    {"lr": "celltype", "dr": "celltype"},
    n_top=0,# 汇总全群连接
)
lr_dr_scores = scores.loc[
    scores.index.str.startswith("lr_"),
    scores.columns.str.startswith("dr_"),
]
lr_dr_scores.to_csv("results/lr_dr_scores_n0.tsv", sep="\t")

print("\n各物种细胞数:")
print(adata.obs["species"].value_counts().to_string())
print("\n联合 UMAP 坐标尺寸:", adata.obsm["X_umap"].shape)
print("\n全群映射分数，行是七鳃鳗群，列是斑马鱼群:")
print(lr_dr_scores.round(3).to_string())
PY

../env/bin/python -u 02_run_samap.py
```

##### 5、画图，但最终没按这个来
```
cat > 03_plot_joint_umap.py <<'PY'
import anndata as ad
import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt

adata = ad.read_h5ad("results/lr_dr_samap.h5ad", backed="r")
xy = adata.obsm["X_umap"]
species = adata.obs["species"].astype(str)
celltype = adata.obs["celltype"].astype(str)

fig, axes = plt.subplots(
    1, 3, figsize=(16, 6), sharex=True, sharey=True,
    layout="constrained",
)

for ax, sid, title, size in [
    (axes[0], "lr", "Lamprey cell types", 2),
    (axes[1], "dr", "Zebrafish cell types", 13),
]:
    for label in sorted(celltype[species == sid].unique()):
        mask = ((species == sid) & (celltype == label)).to_numpy()
        ax.scatter(
            xy[mask, 0], xy[mask, 1],
            s=size, alpha=0.8, linewidths=0, label=label,
        )
    ax.set_title(title)
    ax.legend(loc="upper center", bbox_to_anchor=(0.5, -0.04),
              ncol=2, markerscale=1.6, frameon=False)

for sid, label, color, size in [
    ("lr", "Lamprey", "#E68A32", 2),
    ("dr", "Zebrafish", "#2475A6", 13),
]:
    mask = (species == sid).to_numpy()
    axes[2].scatter(
        xy[mask, 0], xy[mask, 1],
        s=size, alpha=0.8, color=color, linewidths=0, label=label,
    )
axes[2].set_title("SAMap joint UMAP")
axes[2].legend(frameon=False)

for ax in axes:
    ax.set_aspect("equal", adjustable="box")
    ax.set_xticks([])
    ax.set_yticks([])

fig.savefig("results/fig4a_lr_dr_umap.png", dpi=300, bbox_inches="tight")
fig.savefig("results/fig4a_lr_dr_umap.pdf", bbox_inches="tight")
adata.file.close()
PY

../env/bin/python 03_plot_joint_umap.py
```
