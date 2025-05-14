# Migrating to V3.0.0

Upgrading from version 2.x.x to version 3.0.0 introduces several breaking changes. The following steps are necessary to ensure your metagraph functions correctly.

## Dependencies

All changes below should be made to the `Dependencies.scala` file under the `project` directory.

### Tessellation Package Name

Tessellation v3 has introduced a change in package naming. Update the following:

Previously:
```scala
def tessellation(artifact: String): ModuleID = "org.constellation" %% s"tessellation-$artifact" % V.tessellation
```

Now:
```scala
def tessellation(artifact: String): ModuleID = "io.constellationnetwork" %% s"tessellation-$artifact" % V.tessellation
```

### Tessellation Dependencies

Tessellation v3 consolidates multiple dependencies into a single `sdk` module dependency:

Previously:
```scala
object Libraries {
  val tessellationNodeShared = tessellation("node-shared")
  val tessellationCurrencyL0 = tessellation("currency-l0")
  val tessellationCurrencyL1 = tessellation("currency-l1")
}
```

Now:
```scala
object Libraries {
  val tessellationSdk = tessellation("sdk")
}
```

This change also requires updating dependencies in the `build.sbt` file. For modules `l0`, `l1`, and `data-l1`, replace:

```scala
Libraries.tessellationCurrencyL0
Libraries.tessellationCurrencyL1
Libraries.tessellationNodeShared
```

With:
```scala
Libraries.tessellationSdk
```

### Dependencies in Scala Files

Since package names have changed, you must update all import statements in your Scala files:

Find:
```scala
import org.tessellation.
```

Replace with:
```scala
import io.constellationnetwork.
```

## Data Layer

If your metagraph doesn't use the data layer, you can ignore this section. Your metagraph should be ready after applying the changes described above.

However, if you use the data layer, we've introduced breaking changes to the lifecycle functions.

### L0 Lifecycle Functions

Remove the following lifecycle function from your implementation as it's only called in the data-l1 layer:

```scala
override def validateUpdate(
  update: DataUpdate
)(implicit context: L1NodeContext[F]): F[DataApplicationValidationErrorOr[Unit]]
```

### Data L1 Lifecycle Functions

Remove the following lifecycle functions from your implementation as they're only called in the L0 layer:

```scala
override def validateData(
  state: DataState[OnChainState, CalculatedState],
  updates: NonEmptyList[Signed[DataUpdate]]
)(implicit context: L0NodeContext[F]): F[DataApplicationValidationErrorOr[Unit]]

override def combine(
  state: DataState[OnChainState, CalculatedState],
  updates: List[Signed[DataUpdate]]
)(implicit context: L0NodeContext[F]): F[DataState[OnChainState, CalculatedState]]

override def getCalculatedState(implicit context: L0NodeContext[F]): F[(SnapshotOrdinal, CalculatedState)]

override def setCalculatedState(
  ordinal: SnapshotOrdinal,
  state: CalculatedState
)(implicit context: L0NodeContext[F]): F[Boolean]

override def hashCalculatedState(
  state: CalculatedState
)(implicit context: L0NodeContext[F]): F[Hash]
```

## Important Notes

If you attempt to run a v2 metagraph in a v3 hypergraph, your metagraph snapshots will be rejected. This is because v3 introduces new fields, transaction types, and logic that are incompatible with v2 metagraphs. Please ensure you update your metagraph to v3 if you're connecting to a v3 hypergraph.