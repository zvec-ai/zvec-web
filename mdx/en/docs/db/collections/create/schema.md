# Schema (/en/docs/db/collections/create/schema)





A **collection schema** `CollectionSchema` defines the structure that every [document](../../../concepts/data-modeling/#documents) inserted into the collection must conform to.

<Callout className="text-base" type="success">
  The schema in Zvec is **dynamic**: you can add or remove scalar fields and vectors at any time without rebuilding the collection.
</Callout>

`CollectionSchema` has three parts:

1. `name`: An identifier for the collection.
2. `fields`: A list of scalar fields.
3. `vectors`: A list of vector fields.

<div className="fd-steps">
  <div className="fd-step">
    ## Collection Name [#collection-name-step]

    A human-readable identifier for your collection. This name is used internally for reference and logging.
  </div>

  <div className="fd-step">
    ## Scalar Fields [#scalar-fields-step]

    Scalar fields store non-vector (i.e., structured) data — such as strings, numbers, booleans, or arrays.

    Each field is defined using `FieldSchema` with the following properties:

    1. `name`: A unique string identifier for the field within the collection.
    2. [`data_type`](../../../concepts/data-modeling/#scalar-types): The type of data stored — e.g., `STRING`, `INT64`, or array types like `ARRAY_STRING`.
    3. `nullable` (optional): Whether the field is allowed to **have no value** (defaults to `False`).
    4. `index_param` (optional): Enables fast filtering via `InvertIndexParam` ([inverted index](../../../concepts/inverted-index/)) or full-text search via `FtsIndexParam` ([full-text index](../../../concepts/fts-index/)).

    <div className="flex flex-row flex-wrap gap-3 items-center mb-6">
      <PythonLinkButton url="/api-reference/python/schema/#zvec.model.schema.FieldSchema" label="Python API Reference" />

      <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecFieldSchema" label="Node.js API Reference" />

      <JavaLinkButton url="/api-reference/java/org/zvec/binding/FieldSchema.html" label="Java API Reference" />
    </div>

    <Accordions type="multiple">
      <Accordion title="Tips">
        Add an index to fields you plan to filter on. Unindexed fields save storage and write overhead.

        For **inverted indexes** (`InvertIndexParam`), you can optionally activate performance-enhancing (but storage-costly) features:

        * `enable_range_optimization=True` → faster range queries (e.g., `price > 100`)
        * `enable_extended_wildcard=True` → complex string pattern matching (e.g., `name LIKE 'abc%def'`)

        For **full-text indexes** (`FtsIndexParam`), configure the tokenizer and token filters instead. See [full-text search](../../../data-operations/query/fts/#defining-an-fts-field) for details.
      </Accordion>

      <Accordion title="Inverted Index Example" id="inverted-index-example">
        Use `InvertIndexParam()` to configure an [inverted index](../../../concepts/inverted-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a scalar field with inverted index" 
            import zvec

            # [!code word:InvertIndexParam]
            field_schema = zvec.FieldSchema(  # [!code highlight]
                name="string_field_example",
                data_type=zvec.DataType.STRING,
                nullable=True,
                # Enables fast filtering; range queries are supported but unoptimized
                index_param=zvec.InvertIndexParam(enable_range_optimization=False),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a scalar field with inverted index"
            import { ZVecDataType, ZVecFieldSchema, ZVecIndexType } from "@zvec/zvec";

            const fieldSchema: ZVecFieldSchema = {  // [!code highlight]
                name: "string_field_example",
                dataType: ZVecDataType.STRING,
                nullable: true,
                // [!code word:INVERT]
                // Enables fast filtering; range queries are supported but unoptimized
                indexParams: { indexType: ZVecIndexType.INVERT, enableRangeOptimization: false }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a scalar field with inverted index"
            import org.zvec.binding.*;

            // [!code word:createInvert]
            FieldSchema fieldSchema = new FieldSchema(   // [!code highlight]
                    "string_field_example", DataType.STRING, true, 0);

            try (IndexParams invert = IndexParams.createInvert(false, false)) {
                // Enables fast filtering; range queries are supported but unoptimized
                fieldSchema.setIndexParams(invert);   // [!code highlight]
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="Full-Text Index Example" id="fts-example">
        Use `FtsIndexParam()` to configure a [full-text index](../../../concepts/fts-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a field with full-text index" 
            import zvec

            # [!code word:FtsIndexParam]
            fts_field = zvec.FieldSchema(  # [!code highlight]
                name="content",
                data_type=zvec.DataType.STRING,
                nullable=False,
                index_param=zvec.FtsIndexParam(  # [!code highlight]
                    tokenizer_name="standard",
                ),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a field with full-text index"
            import { ZVecDataType, ZVecFieldSchema, ZVecIndexType } from "@zvec/zvec";

            const ftsField: ZVecFieldSchema = {  // [!code highlight]
                name: "content",
                dataType: ZVecDataType.STRING,
                nullable: false,
                // [!code word:FTS]
                indexParams: {
                    indexType: ZVecIndexType.FTS,
                    tokenizerName: "standard"
                }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a field with full-text index"
            import org.zvec.binding.*;

            // [!code word:createFTS]
            FieldSchema ftsField = new FieldSchema(   // [!code highlight]
                    "content", DataType.STRING, false, 0);

            try (IndexParams fts = IndexParams.createFTS("standard", null, null)) {   // [!code highlight]
                ftsField.setIndexParams(fts);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>
    </Accordions>
  </div>

  <div className="fd-step">
    ## Vectors (Embeddings) [#vectors-embeddings-step]

    A vector is defined using `VectorSchema` with the following properties:

    1. `name`: A unique string identifier for the vector within the collection.
    2. [`data_type`](../../../concepts/data-modeling/#vector-types): The numeric format of the vector.
       * [Dense vectors](../../../concepts/vector-embedding/#dense-vectors): `VECTOR_FP32`, `VECTOR_FP16`, etc.
       * [Sparse vectors](../../../concepts/vector-embedding/#sparse-vectors): `SPARSE_VECTOR_FP32`, `SPARSE_VECTOR_FP16`.
    3. `dimension`: Required for dense vectors — the number of dimensions.
    4. `index_param`: Configures the vector index type and similarity metric.

    <div className="flex flex-row flex-wrap gap-3 items-center">
      <PythonLinkButton url="/api-reference/python/schema/#zvec.model.schema.VectorSchema" label="Python API Reference" />

      <NodeJSLinkButton url="/api-reference/nodejs/interfaces/ZVecVectorSchema" label="Node.js API Reference" />

      <JavaLinkButton url="/api-reference/java/org/zvec/binding/FieldSchema.html" label="Java API Reference" />
    </div>

    ### Choosing Vector Index Type [#choosing-vector-index-type]

    The `index_param` allows you to configure the appropriate indexing strategy:

    * `metric_type`: `COSINE`, `L2`, or `IP` (inner product) — &#x2A;Ensure your metric matches how your embeddings were trained!*
    * [`quantize_type`](../../../concepts/vector-index/quantization/) (optional): Compress vectors to reduce index size and speed up search (with slight [recall](../../../concepts/vector-index/#recall-measuring-approximation-quality) trade-off).
    * [`quantizer_param`](../../../concepts/vector-index/quantization/) (optional): Additional quantizer parameters, e.g. `enable_rotate` (reduces quantization recall loss via random rotation).

    <Accordions type="multiple">
      <Accordion title="Flat Index Example">
        Use `FlatIndexParam()` to configure a [Flat index](../../../concepts/vector-index/flat-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:FlatIndexParam]
                index_param=zvec.FlatIndexParam(metric_type=zvec.MetricType.COSINE),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import { ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecVectorSchema } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:FLAT]
                indexParams: { indexType: ZVecIndexType.FLAT, metricType: ZVecMetricType.COSINE }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createFlat]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            try (IndexParams flat = IndexParams.createFlat(MetricType.COSINE)) {   // [!code highlight]
                vectorSchema.setIndexParams(flat);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="HNSW Index Example" id="hnsw-example">
        Use `HnswIndexParam()` to configure an [HNSW index](../../../concepts/vector-index/hnsw-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:HnswIndexParam]
                index_param=zvec.HnswIndexParam(
                    metric_type=zvec.MetricType.COSINE,
                    ef_construction=700,
                    quantize_type=zvec.QuantizeType.INT8,
                    quantizer_param=zvec.QuantizerParam(enable_rotate=True),
                ),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import {
                ZVecDataType,
                ZVecIndexType,
                ZVecMetricType,
                ZVecQuantizeType,
                ZVecVectorSchema,
            } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:HNSW]
                indexParams: {
                    indexType: ZVecIndexType.HNSW,
                    metricType: ZVecMetricType.COSINE,
                    efConstruction: 700,
                    quantizeType: ZVecQuantizeType.INT8,
                    quantizerParams: { enableRotate: true },
                },
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createHNSWQuantized]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            // quantize_type compresses vectors; the Java binding takes m and efConstruction explicitly
            try (IndexParams hnsw = IndexParams.createHNSWQuantized(   // [!code highlight]
                    MetricType.COSINE, 16, 700, QuantizeType.INT8)) {
                vectorSchema.setIndexParams(hnsw);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="HNSW-PQ8 Index Example" id="pq-example">
        Requires **Python SDK 0.8.1 or later**. This example creates an HNSW-PQ8 collection with OPQ at `./hnsw_pq`; use a new path. The highlighted lines enable PQ, configure its codebooks, and train the index.

        The synthetic vectors make this example self-contained; use representative embeddings in practice. After inserting data, `collection.optimize()` trains the codebooks and builds the PQ index. Before optimization, queries use the raw Flat index.

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Build an HNSW-PQ8 index" 
            import random
            import zvec

            schema = zvec.CollectionSchema(
                name="hnsw_pq",
                vectors=[
                    zvec.VectorSchema(
                        name="embedding",
                        data_type=zvec.DataType.VECTOR_FP32,
                        dimension=128,
                        index_param=zvec.HnswIndexParam(
                            metric_type=zvec.MetricType.L2,
                            quantize_type=zvec.QuantizeType.PQ,  # [!code highlight]
                            quantizer_param=zvec.QuantizerParam(
                                num_chunk=16,
                                num_bits=8,  # [!code highlight]
                                enable_rotate=True,
                            ),
                        ),
                    )
                ],
            )
            collection = zvec.create_and_open("./hnsw_pq", schema)
            try:
                rng = random.Random(42)
                for start in range(0, 1024, 128):
                    statuses = collection.insert([
                        zvec.Doc(
                            id=str(i),
                            vectors={"embedding": [rng.uniform(-1, 1) for _ in range(128)]},
                        )
                        for i in range(start, start + 128)
                    ])
                    assert all(status.ok() for status in statuses)
                collection.optimize()  # [!code highlight]
            finally:
                collection.close()
            ```
          </CodeBlockTab>
        </CodeBlockTabs>

        Run the [PQ query and refinement example](../../../data-operations/query/single-vector/#query-refinement) next to search this collection. IVF-PQ4, FastScan, and parameter trade-offs are covered in [Product Quantization](../../../concepts/vector-index/quantization/product-quantization/).
      </Accordion>

      <Accordion title="HNSW-RaBitQ Index Example" id="hnsw-rabitq-example">
        Use `HnswRabitqIndexParam()` to configure an [HNSW-RaBitQ index](../../../concepts/vector-index/hnsw-rabitq-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:HnswRabitqIndexParam]
                index_param=zvec.HnswRabitqIndexParam(
                    metric_type=zvec.MetricType.COSINE,
                    total_bits=7,
                    num_clusters=64,
                ),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import { ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecVectorSchema } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:HNSW_RABITQ]
                indexParams: {
                    indexType: ZVecIndexType.HNSW_RABITQ,
                    metricType: ZVecMetricType.COSINE,
                    totalBits: 7,
                    numClusters: 64
                }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createHNSWQuantized]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            // HNSW-RaBitQ reuses the HNSW index params; RaBitQ is selected through the quantize type.
            // total_bits and num_clusters are not exposed by the Java binding, so the engine defaults apply.
            try (IndexParams hnswRabitq = IndexParams.createHNSWQuantized(   // [!code highlight]
                    MetricType.COSINE, 16, 700, QuantizeType.RABITQ)) {
                vectorSchema.setIndexParams(hnswRabitq);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="IVF Index Example" id="ivf-example">
        Use `IVFIndexParam()` to configure an [IVF index](../../../concepts/vector-index/ivf-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:IVFIndexParam]
                index_param=zvec.IVFIndexParam(metric_type=zvec.MetricType.COSINE, n_list=1000),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import { ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecVectorSchema } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:IVF]
                indexParams: { indexType: ZVecIndexType.IVF, metricType: ZVecMetricType.COSINE, nList: 1000 }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createIVF]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            try (IndexParams ivf = IndexParams.createIVF(MetricType.COSINE, 1000, 100, false)) {   // [!code highlight]
                vectorSchema.setIndexParams(ivf);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="IVF-RaBitQ Index Example" id="ivf-rabitq-example">
        Use `IvfRabitqIndexParam()` to configure an [IVF-RaBitQ index](../../../concepts/vector-index/ivf-rabitq-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:IvfRabitqIndexParam]
                index_param=zvec.IvfRabitqIndexParam(
                    metric_type=zvec.MetricType.COSINE,
                    nlist=1024,
                    total_bits=7,
                    sample_count=0,
                ),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import { ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecVectorSchema } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:IVF_RABITQ]
                indexParams: {
                    indexType: ZVecIndexType.IVF_RABITQ,
                    metricType: ZVecMetricType.COSINE,
                    nList: 1024,
                    totalBits: 7,
                    sampleCount: 0,
                },
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createIvfRabitq]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            try (IndexParams ivfRabitq = IndexParams.createIvfRabitq(   // [!code highlight]
                    MetricType.COSINE, 1024, 7, 0)) {
                vectorSchema.setIndexParams(ivfRabitq);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>

      <Accordion title="DiskANN Index Example" id="diskann-example">
        Use `DiskAnnIndexParam()` to configure a [DiskANN index](../../../concepts/vector-index/diskann-index/).

        <CodeBlockTabs defaultValue="Python" groupId="code-demo">
          <CodeBlockTabsList>
            <CodeBlockTabsTrigger value="Python">
              Python
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Node.js">
              Node.js
            </CodeBlockTabsTrigger>

            <CodeBlockTabsTrigger value="Java">
              Java
            </CodeBlockTabsTrigger>
          </CodeBlockTabsList>

          <CodeBlockTab value="Python">
            ```python  title="Define a vector embedding" 
            import zvec

            vector_schema = zvec.VectorSchema(  # [!code highlight]
                name="dense_vector_example",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=768,
                # [!code word:DiskAnnIndexParam]
                index_param=zvec.DiskAnnIndexParam(
                    metric_type=zvec.MetricType.COSINE,
                    max_degree=64,
                    list_size=100,
                    pq_chunk_num=96,
                ),
            )
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Node.js">
            ```ts  title="Define a vector embedding"
            import { ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecVectorSchema } from "@zvec/zvec";

            const vectorSchema: ZVecVectorSchema = {  // [!code highlight]
                name: "dense_vector_example",
                dataType: ZVecDataType.VECTOR_FP32,
                dimension: 768,
                // [!code word:DISKANN]
                indexParams: {
                    indexType: ZVecIndexType.DISKANN,
                    metricType: ZVecMetricType.COSINE,
                    maxDegree: 64,
                    listSize: 100,
                    pqChunkNum: 96
                }
            };
            ```
          </CodeBlockTab>

          <CodeBlockTab value="Java">
            ```java  title="Define a vector embedding"
            import org.zvec.binding.*;

            // [!code word:createDiskAnn]
            FieldSchema vectorSchema = new FieldSchema(   // [!code highlight]
                    "dense_vector_example", DataType.VECTOR_FP32, false, 768);

            try (IndexParams diskAnn = IndexParams.createDiskAnn(   // [!code highlight]
                    MetricType.COSINE, 64, 100, 96)) {
                vectorSchema.setIndexParams(diskAnn);
            }
            ```
          </CodeBlockTab>
        </CodeBlockTabs>
      </Accordion>
    </Accordions>
  </div>
</div>

## Full Schema Example [#full-schema-example]

<Accordions type="single">
  <Accordion title="Code Example">
    This example uses an [inverted index](../../../concepts/inverted-index/) and an [HNSW index](../../../concepts/vector-index/hnsw-index/).

    <CodeBlockTabs defaultValue="Python" groupId="code-demo">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="Python">
          Python
        </CodeBlockTabsTrigger>

        <CodeBlockTabsTrigger value="Node.js">
          Node.js
        </CodeBlockTabsTrigger>

        <CodeBlockTabsTrigger value="Java">
          Java
        </CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="Python">
        ```python  title="Define a collection schema" 
        import zvec

        collection_schema = zvec.CollectionSchema(  # [!code highlight]
            name="example_collection",
            fields=[  # [!code highlight]
                zvec.FieldSchema(
                    name="string_field_example",
                    data_type=zvec.DataType.STRING,
                    nullable=True,
                    index_param=zvec.InvertIndexParam(enable_range_optimization=False),
                ),
            ],
            vectors=[  # [!code highlight]
                zvec.VectorSchema(
                    name="dense_vector_example",
                    data_type=zvec.DataType.VECTOR_FP32,
                    dimension=768,
                    index_param=zvec.HnswIndexParam(metric_type=zvec.MetricType.COSINE),
                ),
            ],
        )
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="Define a collection schema"
        import { ZVecCollectionSchema, ZVecDataType, ZVecIndexType, ZVecMetricType } from "@zvec/zvec";

        const collectionSchema: ZVecCollectionSchema = new ZVecCollectionSchema({   // [!code highlight]
            name: "example_collection",
            fields: [   // [!code highlight]
                {
                    name: "string_field_example",
                    dataType: ZVecDataType.STRING,
                    nullable: true,
                    indexParams: { indexType: ZVecIndexType.INVERT, enableRangeOptimization: false }
                }
            ],
            vectors: [  // [!code highlight]
                {
                    name: "dense_vector_example",
                    dataType: ZVecDataType.VECTOR_FP32,
                    dimension: 768,
                    indexParams: { indexType: ZVecIndexType.HNSW, metricType: ZVecMetricType.COSINE }
                }
            ]
        });
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Define a collection schema"
        import org.zvec.binding.*;

        CollectionSchema collectionSchema = new CollectionSchema("example_collection");   // [!code highlight]

        // Scalar fields
        try (FieldSchema stringField = new FieldSchema("string_field_example", DataType.STRING, true, 0);
             IndexParams invert = IndexParams.createInvert(false, false)) {
            stringField.setIndexParams(invert);
            collectionSchema.addField(stringField);   // [!code highlight]
        }

        // Vector fields
        try (FieldSchema vectorField = new FieldSchema("dense_vector_example", DataType.VECTOR_FP32, false, 768);
             IndexParams hnsw = IndexParams.createHNSW(MetricType.COSINE, 16, 200)) {
            vectorField.setIndexParams(hnsw);
            collectionSchema.addField(vectorField);   // [!code highlight]
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>
