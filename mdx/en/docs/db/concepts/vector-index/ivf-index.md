# IVF Index (/en/docs/db/concepts/vector-index/ivf-index)









## How It Works [#how-it-works]

IVF operates by **partitioning the entire vector space into clusters**. The number of clusters is controlled by the parameter [`n_list`](#key-parameters) (short for "number of lists").

### Indexing Phase ⚙️ [#indexing-phase-️]

1. **Clustering**: The algorithm first applies a clustering algorithm, creating `n_list` clusters. Each cluster is represented by its centroid — a central point that best represents all vectors assigned to that cluster.

2. **Assignment**: Each vector in the dataset is assigned to the **cluster whose centroid is closest** to it. The vector is then stored in an inverted list (also called a "bucket") associated with that centroid. The index essentially becomes a mapping from centroids to their associated vectors.

<img alt="IVF indexing" src="__img0" />

### Query Phase 🔍 [#query-phase-]

1. **Centroid Selection**: When a query vector arrives, the system first computes distances between the query and all `n_list` centroids to identify the `n_probe` nearest centroids (`n_probe` is a parameter that controls how many centroids to consider).

2. **Local Search**: Instead of scanning the entire dataset of `N` vectors, the search is **restricted to only the vectors stored in the `n_probe` selected buckets**. A brute-force (or refined) search is then performed within those buckets to find the nearest neighbors.

<img alt="IVF Query" src="__img1" />

## When to Use an IVF Index [#when-to-use-an-ivf-index]

* ✅ Your vector dataset exhibits natural clustering or locality structure
* ✅ You're working with very large datasets and memory efficiency is critical
* ✅ You need to tune parameters to achieve optimal performance

<Callout className="text-base" type="idea">
  **Best Practice**:

  * IVF works best on datasets with inherent clustering structure.
  * For even greater memory efficiency and scalability, combine it with Product Quantization (PQ).
  * The performance of IVF is highly sensitive to parameters like `n_list`. As such, IVF is best suited for practitioners who can systematically experiment with, validate, and optimize these settings for their specific data distribution and latency-recall requirements.
</Callout>

## Advantages [#advantages]

1. ✨ **Compatibility** — Often used as a base layer in composite indexes (e.g., IVF-PQ) for further optimization
2. ✨ **Scalability** — Query time scales approximately as &#x2A;*O(N / `n_list` × `n_probe`)**, making it highly efficient for large `N` when `n_list` is large and `n_probe` is small
3. ✨ **Memory Efficiency** — Stores vectors in compact inverted lists with minimal overhead from centroids and list pointers, typically uses significantly less memory than graph-based methods like [HNSW](../hnsw-index/)

## Trade-offs [#trade-offs]

1. ⚠️ **Indexing Overhead** — Building the index requires clustering, which can be computationally intensive and slower to build than indexes like [HNSW](../hnsw-index/)
2. ⚠️ **Parameter Sensitivity** — Accuracy and latency are highly dependent on the choice of `n_list` and `n_probe`

To compress vectors with PQ4 or PQ8, see [Product Quantization](../quantization/product-quantization/) for configuration, OPQ training, and query refinement.

## Key Parameters [#key-parameters]

### Index-Time Parameters [#index-time-parameters]

<div className="flex flex-row flex-wrap gap-3 items-center">
  <CodeExampleLinkButton url="../../../collections/create/schema/#ivf-example" label="Code Example" />

  <PythonLinkButton url="/api-reference/python/params/#zvec.model.param.IVFIndexParam" label="Python API Reference" />

  <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecIVFIndexParams" label="Node.js API Reference" />

  <JavaLinkButton url="/api-reference/java/org/zvec/binding/IndexParams.html#createIVF(org.zvec.binding.MetricType,int,int,boolean)" label="Java API Reference" />
</div>

| Parameter       | Description                                                                                                       | Tuning Guidance                                                                                                                                                                                                                                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `metric_type`   | **Similarity metric** used to compare vectors                                                                     | Choose based on how your embeddings were trained                                                                                                                                                                                                                                                                    |
| `n_list`        | **Number of clusters** (inverted lists) — the vector space is partitioned into this many clusters during indexing | • Start with `n_list` ≈ $\sqrt{N}$, where `N` is the number of vectors <br /> • Larger `n_list` → ✨ finer partitioning, smaller buckets, faster search — but ⚠️ higher indexing cost and more centroids to manage <br /> • Smaller `n_list` → ✨ faster index construction — but ⚠️ larger buckets and slower search |
| `n_iters`       | **Centroid refinement iterations** — number of passes to optimize cluster centroids during indexing               | • Higher `n_iters` → <br /> ✨ better clustering quality <br /> ⚠️ longer index build time                                                                                                                                                                                                                           |
| `quantize_type` | **Vector quantization method** to apply <br /> Defaults to no quantization                                        | See [Quantization](../quantization/) for more details                                                                                                                                                                                                                                                               |

### Query-Time Parameters [#query-time-parameters]

<div className="flex flex-row flex-wrap gap-3 items-center">
  <CodeExampleLinkButton url="../../../data-operations/query/single-vector/#ivf-example" label="Code Example" />

  <PythonLinkButton url="/api-reference/python/params/#zvec.model.param.IVFQueryParam" label="Python API Reference" />

  <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecIVFQueryParams" label="Node.js API Reference" />

  <JavaLinkButton url="/api-reference/java/org/zvec/binding/IvfQueryParams.html" label="Java API Reference" />
</div>

| Parameter   | Description                                                                                                          | Tuning Guidance                                                                                                                                                                                                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `n_probe`   | **Number of clusters to search at query time** — the system retrieves candidates only from these nearest clusters.   | • Higher `n_probe` → <br /> ✨ higher recall <br /> ⚠️ slower queries                                                                                                                                                                               |
| `radius`    | **Distance (similarity) threshold** for range-based filtering — only documents satisfying the threshold are returned | Example: <br /> • With inner product `MetricType.IP`, set `radius=0.6` to  keep only results with score > 0.6 <br /> ✅ Use when: You want to filter out low-quality matches <br /> 🚫 Skip when: You want all top-k results, regardless of quality |
| `is_linear` | Forces a **brute-force linear search** instead of using the index                                                    | 🐌 Very slow for large datasets! <br /> ✅ Only use for: Debugging, tiny collections, or verifying index accuracy                                                                                                                                   |
