# 删除 (/zh/docs/db/data-operations/delete)





Zvec 提供两种删除 [Document](../../concepts/data-modeling/#documents) 的方式。请根据场景选择合适的方法：

| 方法                   | 输入                             | 使用场景                             |
| -------------------- | ------------------------------ | -------------------------------- |
| `delete()`           | 一个或多个 Document `id`            | 已知要删除的 Document 的确切 ID 时使用       |
| `delete_by_filter()` | 过滤表达式（如 `publish_year < 1900`） | 基于字段值批量删除——适用于清理符合特定条件的 Document |

<Callout className="text-base" type="warn">
  删除操作是**即时**且**不可逆**的。
  执行删除前请务必仔细核对输入。
</Callout>

***

## 按 ID 删除 [#按-id-删除]

假设你已打开 Collection 并准备好 `collection` 对象。

<Accordions type="single">
  <Accordion title="代码示例">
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
        ```python  title="打开 Collection" 
        import zvec

        collection = zvec.open(path="/path/to/example/collection")  # [!code highlight]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="打开 Collection"
        import { ZVecCollection, ZVecOpen } from "@zvec/zvec";

        const collection: ZVecCollection = ZVecOpen("/path/to/example/collection");   // [!code highlight]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="打开 Collection"
        import java.util.Arrays;
        import java.util.Collections;
        import org.zvec.binding.*;

        Collection collection = Zvec.open("/path/to/example/collection", null);   // [!code highlight]
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>

使用 `delete()` 在已知确切 ID 时删除一个或多个 Document。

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
    ```python  title="按 ID 删除 Document" 
    # 删除单个 Document
    result = collection.delete(ids="doc_id_1")              # [!code highlight]
    print(result)  # {"code":0} 表示成功

    # 批量删除多个 Document
    result = collection.delete(ids=["doc_id_2", "doc_id_3"])    # [!code highlight]
    print(result)  # [{"code":0}, {"code":0}]
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="按 ID 删除 Document"
    // 删除单个 Document
    let result = collection.deleteSync("doc_id_1");   // [!code highlight]
    console.log(result);  // { ok: true } 表示成功

    // 批量删除多个 Document
    let results = collection.deleteSync(["doc_id_2", "doc_id_3"]);  // [!code highlight]
    console.log(results);   // [ { ok: true }, { ok: true } ]
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="按 ID 删除 Document"
    // 删除单个 Document
    Collection.WriteResult result = collection.delete(Collections.singletonList("doc_id_1"));   // [!code highlight]
    System.out.println(result);  // WriteResult{success=1, errors=0} 表示成功

    // 批量删除多个 Document
    Collection.WriteResult results = collection.delete(Arrays.asList("doc_id_2", "doc_id_3"));   // [!code highlight]
    System.out.println(results);  // WriteResult{success=2, errors=0}
    ```
  </CodeBlockTab>
</CodeBlockTabs>

<Callout className="text-base" type="info">
  * Python 和 Node.js：传入单个 `id` 时，`delete()` 返回一个 `Status` 对象；传入 `id` 列表时，返回相同顺序的 `Status` 对象列表。
  * Java：`delete()` 始终返回单个聚合的 `Collection.WriteResult`（`successCount` / `errorCount`），不存在的 `id` 会计入 errors。
</Callout>

***

## 按筛选条件删除 [#按筛选条件删除]

使用 `delete_by_filter()` 删除所有匹配布尔 `filter` 表达式的 Document。

`filter` 可以引用标量字段（如 `publish_year`、`language`），使用[比较和逻辑运算符](../query/filter/#supported-filter-syntax)。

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
    ```python  title="按过滤条件删除 Document" 
    # 删除所有 1900 年之前出版的书
    collection.delete_by_filter(filter="publish_year < 1900")   # [!code highlight]

    # 组合过滤条件
    collection.delete_by_filter(                                # [!code highlight]
        filter='publish_year < 1900 AND (language = "English" OR language = "Chinese")'
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="按过滤条件删除 Document"
    // 删除所有 1900 年之前出版的书（同步）
    collection.deleteByFilterSync("publish_year < 1900");   // [!code highlight]

    // 删除所有 1900 年之前出版的书（异步）
    await collection.deleteByFilter("publish_year < 1900");   // [!code highlight]

    // 组合过滤条件
    collection.deleteByFilterSync('publish_year < 1900 AND (language = "English" OR language = "Chinese")');  // [!code highlight]
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="按过滤条件删除 Document"
    // 删除所有 1900 年之前出版的书
    collection.deleteByFilter("publish_year < 1900");   // [!code highlight]

    // 组合过滤条件
    collection.deleteByFilter(   // [!code highlight]
            "publish_year < 1900 AND (language = \"English\" OR language = \"Chinese\")");
    ```
  </CodeBlockTab>
</CodeBlockTabs>
