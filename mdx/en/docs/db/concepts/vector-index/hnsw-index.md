# HNSW Index (/en/docs/db/concepts/vector-index/hnsw-index)







## How It Works [#how-it-works]

[HNSW](https://arxiv.org/abs/1603.09320) builds a **multi-layer graph structure** where each node represents a vector and edges connect nodes based on similarity.

<img alt="HNSW Example" src="__img0" />

* Layers form a hierarchy 🪜
  * **Upper layers** are sparse with fewer nodes, acting as "highways" for fast long-range navigation.
  * **Lower layers** are dense with more nodes, providing fine-grained local neighborhood connectivity.
* How search works (coarse → fine) 🔍
  1. Start from an **entry point** at the top layer.
  2. At the current layer, you greedily walk to neighbors that are closer to the query vector, until you can't get any closer.
  3. Then you **drop down one layer** at that position and repeat the same greedy search.
  4. On the **lowest layer**, this process is done more carefully (with a candidate list) to refine the result.
* **Why this is fast and accurate** ⚡ 🎯
  * **Fast**: Upper layers let you jump quickly to the right region without visiting most points.
  * **Accurate**: The dense bottom layer lets you explore the local neighborhood thoroughly, so recall stays high.

## When to Use an HNSW Index? [#when-to-use-an-hnsw-index]

* ✅ Real-time, low-latency applications (e.g., conversational AI and live recommendations)
* ✅ Production systems requiring consistent high recall with minimal latency

<Callout className="text-base" type="idea">
  **Best Practice**: HNSW is our **recommended default** for most production use cases. It strikes an excellent balance between speed, accuracy, and robustness.
</Callout>

## Advantages [#advantages]

1. ✨ **Near-logarithmic query time** — Typically &#x2A;*O(log n)** for large datasets
2. ✨ **Consistently high recall** across diverse data distributions
3. ✨ **Faster indexing** than many alternatives (e.g., [IVF-based](../ivf-index/) methods)

## Trade-offs [#trade-offs]

1. ⚠️ **Higher memory footprint** — Graph links require additional storage (scales with [`m`](#index-time-parameters))
2. ⚠️ &#x2A;*Indexing complexity of O(n log n)** — Slower build time than [Flat index](../flat-index/) (but often faster than [IVF](../ivf-index/))

To compress vectors with PQ4 or PQ8, see [Product Quantization](../quantization/product-quantization/) for configuration, OPQ training, and query refinement.

## Key Parameters [#key-parameters]

<Callout className="text-base" type="idea">
  **Tuning Tip**: Start with defaults, then adjust `ef` first for recall/latency trade-offs. Only if needed, increase `ef_construction` or `m` for better accuracy — but expect slower indexing and higher memory use.
</Callout>

### Index-Time Parameters [#index-time-parameters]

<div className="flex flex-row flex-wrap gap-3 items-center">
  <CodeExampleLinkButton url="../../../collections/create/schema/#hnsw-example" label="Code Example" />

  <PythonLinkButton url="/api-reference/python/params/#zvec.model.param.HnswIndexParam" label="Python API Reference" />

  <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecHnswIndexParams" label="Node.js API Reference" />

  <JavaLinkButton url="/api-reference/java/org/zvec/binding/IndexParams.html#createHNSW(org.zvec.binding.MetricType,int,int)" label="Java API Reference" />
</div>

| Parameter         | Description                                                                                                                                        | Tuning Guidance                                                                                                                                |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `metric_type`     | **Similarity metric** used to compare vectors                                                                                                      | Choose based on how your embeddings were trained                                                                                               |
| `m`               | **Max neighbors per node** — The maximum number of bidirectional links created for each node during graph construction                             | • Higher `m` → <br /> ✨ better recall and graph connectivity <br /> ⚠️ more memory usage and higher latency for both indexing and search       |
| `ef_construction` | **Index-time candidate pool size** — Determines how many neighboring candidates the algorithm considers when inserting a new vector into the graph | • Higher `ef_construction` → <br /> ✨ better graph quality and higher recall <br /> ⚠️ longer index build time (*does not affect query speed*) |
| `quantize_type`   | **Vector quantization method** to apply <br /> Defaults to no quantization                                                                         | See [Quantization](../quantization/) for more details                                                                                          |

### Query-Time Parameters [#query-time-parameters]

<div className="flex flex-row flex-wrap gap-3 items-center">
  <CodeExampleLinkButton url="../../../data-operations/query/single-vector/#hnsw-example" label="Code Example" />

  <PythonLinkButton url="/api-reference/python/params/#zvec.model.param.HnswQueryParam" label="Python API Reference" />

  <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecHnswQueryParams" label="Node.js API Reference" />

  <JavaLinkButton url="/api-reference/java/org/zvec/binding/HnswQueryParams.html" label="Java API Reference" />
</div>

| Parameter          | Description                                                                                                                                                                 | Tuning Guidance                                                                                                                                                                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ef`               | **Query-time candidate pool size** — Determines how many potential neighbors are explored at each step during graph traversal at query time                                 | • Higher `ef` → <br /> ✨ higher recall <br /> ⚠️ higher query latency <br /><br /> 💡 If you're missing results at `ef=300`, try bumping it up to `500` or even higher to cast a wider net.                                                        |
| `radius`           | **Distance (similarity) threshold** for range-based filtering — only documents satisfying the threshold are returned                                                        | Example: <br /> • With inner product `MetricType.IP`, set `radius=0.6` to  keep only results with score > 0.6 <br /> ✅ Use when: You want to filter out low-quality matches <br /> 🚫 Skip when: You want all top-k results, regardless of quality |
| `is_linear`        | Forces a **brute-force linear search** instead of using the index                                                                                                           | 🐌 Very slow for large datasets! <br /> ✅ Only use for: Debugging, tiny collections, or verifying index accuracy                                                                                                                                   |
| `is_using_refiner` | **Enables exact score refinement** (recomputes exact similarity scores) for top candidates — helpful for **quantized** vectors to recover accuracy and boost recall quality | ✅ Recommended: When you need higher accuracy for quantized vectors <br /> ⚠️ Adds latency due to exact re-scoring                                                                                                                                  |
