## Spark-shell
* with cluster
  * `spark2-shell --master yarn`

## GraphX
```scala
import org.apache.spark._
import org.apache.spark.graphx._
// To make some of the examples work we will also need RDD
import org.apache.spark.rdd.RDD

// Create an RDD for the vertices
val users: RDD[(VertexId, (String, String))] =
  sc.parallelize(Array((3L, ("rxin", "student")), (7L, ("jgonzal", "postdoc")),
                       (5L, ("franklin", "prof")), (2L, ("istoica", "prof"))))

// Create an RDD for the vertices
val users: RDD[(VertexId, String)] =
  sc.parallelize(Array((3L, "rxin"), (7L, "jgonzal"),
                       (5L, "franklin"), (2L, "istoica")))
// Create an RDD for edges
val relationships: RDD[Edge[String]] =
  sc.parallelize(Array(Edge(3L, 7L, "collab"),    Edge(5L, 3L, "advisor"),
                       Edge(2L, 5L, "colleague"), Edge(5L, 7L, "pi")))
// Define a default user in case there are relationship with missing user
val defaultUser = "John Doe"

// Build the initial Graph
val graph = Graph(users, relationships, defaultUser)

// Simple usage
graph.vertices.filter { case (id, name) => name == "rxin" }.count
graph.edges.filter(e => e.srcId > e.dstId).count

import scala.util.Random
// Pregel
val sssp = graph.pregel("", 10, EdgeDirection.Either)(
  (id, name, newName) => Random.shuffle(Array(name, newName).toList).head, // Vertex Program
  triplet => {
    Iterator((triplet.dstId, triplet.srcAttr + triplet.attr))
  },
  (a, b) => Random.shuffle(Array(a, b).toList).head
)

println(sssp.vertices.collect.mkString("\n"))
```