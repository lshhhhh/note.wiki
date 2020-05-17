## Spark-shell
* with cluster
  * `spark2-shell --master yarn`

## GraphX
* `VD`: vertex data type
* `ED`: edge data type
* `graph.pregel(list1)(list2)`
    * list1: [the initial message, the maximum number of iterations, the edge direction in which to send messages]
    * list2: [receiving messages (the vertex program, vprog), computing messages (sendMsg), combining messages (mergeMsg)]
        * vprog: message를 수신하고 새 vertex 값을 계산하는 vertex program
        * sendMsg: 다른 vertex로 message를 보내는데 사용하는 함수
        * mergeMsg: 두 개의 수신 message를 가져다가 하나의 message로 merge
        ```
        (vertex j  ) -> [sendMsg] -> (vertex i [mergeMsg] -> [vprog]) -> vertex k
        (vertex j+1) -> [sendMsg] r>                                  l> vertex k+1
        ```
```scala
import org.apache.spark._
import org.apache.spark.graphx._
// To make some of the examples work we will also need RDD
import org.apache.spark.rdd.RDD

// Create an RDD for the vertices
/*
val users: RDD[(VertexId, (String, String))] =
  sc.parallelize(Array((3L, ("rxin", "student")), (7L, ("jgonzal", "postdoc")),
                       (5L, ("franklin", "prof")), (2L, ("istoica", "prof"))))
*/
val users: RDD[(VertexId, String)] =
  sc.parallelize(Array((3L, "sohyeon"), (4L, "jihwan"),
                       (5L, "jiyoon"), (7L, "woojeong")))
// Create an RDD for edges
val relationships: RDD[Edge[String]] =
  sc.parallelize(Array(Edge(3L, 4L, "1"), Edge(4L, 3L, "1"),
                       Edge(5L, 7L, "1"), Edge(5L, 7L, "1")))
// Define a default user in case there are relationship with missing user
val defaultUser = "John Doe"

// Build the initial Graph
val graph = Graph(users, relationships, defaultUser)

// Simple usage
graph.vertices.filter { case (id, name) => name == "rxin" }.count
graph.edges.filter(e => e.srcId > e.dstId).count

import scala.util.Random
// Pregel

val sssp = graph.pregel("", 2, EdgeDirection.Either)(
  (id, attr, msgSum) => attr + "/" + msgSum,
  triplet => {
    Iterator((triplet.dstId, triplet.srcAttr))
  },
  (a, b) => Random.shuffle(Array(a, b).toList).head
)

println(sssp.vertices.collect.mkString("\n"))
```