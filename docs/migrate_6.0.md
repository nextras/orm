## Migration Guide for 6.0

### BC Breaks

- **Relational comparisons with `null` in `ArrayCollection` follow database filtering semantics** - the `<`, `<=`, `>`, and `>=` operators now return `false` when either operand is `null`. Previously, PHP comparisons or property comparators could include entities whose corresponding SQL comparison would exclude them. This affects filtering over nullable properties and comparisons against `null`.

- **`IProperty::setRawValue()` must not validate the value** - the method now only stores the passed raw value; it must neither convert it to the runtime representation nor validate it. Both the conversion and any validation are deferred to read time (`getInjectedValue()` / `getRawValue()`).

  This fixes premature initialization of non-nullable wrapped properties — reading such a property via `IEntity::getProperty()`, or creating an entity through `EntityCreator`, no longer triggers validation before the actual value is set.

  If you maintain a **custom property wrapper**:
  - Any validation previously performed in `setRawValue()` must be moved to read time — `setRawValue()` may be called with a value that is not yet known to be valid (or that is about to be overwritten before it is ever read).
  - `Nextras\Orm\Entity\ImmutableValuePropertyWrapper` already implements this: it keeps the raw value, converts it lazily via `convertFromRawValue()` on read, and validates nullability centrally. Your `convertFromRawValue()` is free to validate the (converted) value as before — it is simply invoked lazily now.

  As a consequence, an invalid raw value now surfaces its exception when the value is **read** rather than when it is **set** (i.e. during hydration / `setRawValue()`).

- **`Model` constructor changed & `Model::getConfiguration()` removed** - the repository configuration array is gone. The model now delegates all repository lookups to its `IRepositoryLoader`.

  ```php
  // before
  new Model($configuration, $repositoryLoader, $metadataStorage);
  Model::getConfiguration($repositories); // removed

  // after
  new Model($repositoryLoader, $metadataStorage);
  ```

  This affects you only if you instantiate `Model` manually (i.e. not via the Nette DI extension or `SimpleModelFactory`). The entity-to-repository and name-to-repository maps are now owned by the loader (see below).

- **`IRepositoryLoader` interface reworked** - if you maintain a custom repository loader, update it to the new contract:
  - `getRepository()` now returns `IRepository|null` (previously non-nullable). The `Model` throws when it receives `null`.
  - `isCreated()` was **removed**; implement `getInitializedRepositories(): list<IRepository<*>>` instead (returns the already-instantiated repositories, used by `flush()` / `clear()` / `refreshAll()`).
  - Added `hasRepositoryByName(string $name): bool` and `getRepositoryByName(string $name): IRepository|null`.
  - Added `getRepositoryClassNameForEntity(string $entityClassName): ?string` - resolves the repository managing a given entity class (previously the `Model` held this map itself).

- **Removed `Nextras\Orm\Bridges\NetteDI\RepositoryLoader`** - replaced by `Nextras\Orm\Bridges\NetteDI\DiRepositoryLoader`, which implements the new `IRepositoryLoader` contract and reads repositories lazily from the Nette DI container.

- **`IRepositoryFinder` interface reworked** - if you implement a custom repository finder for the Nette DI bridge:
  - Constructor arguments were reordered to `__construct(ContainerBuilder $builder, OrmExtension $extension, string $modelClass)`.
  - `loadConfiguration(): ?array` was replaced by `registerRepositories(): void` (register your repository service definitions here).
  - `beforeCompile(): ?array` was replaced by `resolveRepositories(): list<DiRepositoryEntry>` (return the resolved repository service definitions; the `OrmExtension` wires them to the model). See the new `Nextras\Orm\Bridges\NetteDI\DiRepositoryEntry` value object.

- **`MetadataParserFactory` constructor gained `$extensions`** - it now accepts `list<Nextras\Orm\Extension>` as its first constructor argument and forwards them to the `MetadataParser`. If you register a custom `nextras.orm.metadataParserFactory` service or construct the factory manually, account for the new argument.

- **`SimpleModelFactory` / `SimpleRepositoryLoader` signatures changed** (relevant for non-Nette, manual model bootstrapping):
  - `SimpleModelFactory::__construct()` gained a trailing `array $extensions = []` parameter (`list<Extension>`).
  - `SimpleRepositoryLoader::__construct()` gained a second `array $entityClassNameToClassNameMap = []` parameter (map of entity class name → managing repository class name), needed for `getRepositoryClassNameForEntity()`.

- **`ICollection::orderBy()` accepts `SortDirection`** - the `$direction` parameter type was widened from `string` to `string|\SortDirection`. If you maintain a **custom `ICollection` implementation**, override `orderBy()` in a collection subclass, or override `DbalQueryBuilderHelper::processOrderDirection()`, widen the parameter type accordingly (it works on PHP < 8.6 even without the polyfill). Calling code is not affected.

### New Features

- **PHP 8.6 `SortDirection` enum** - `ICollection::orderBy()` accepts PHP's native `SortDirection` enum as a sorting direction, both as the second argument and as a value in the array form. `SortDirection::Ascending` is the same as `ICollection::ASC`, `SortDirection::Descending` is the same as `ICollection::DESC`; the `ICollection` constants stay supported and are still needed for explicit null placement. On PHP 8.1–8.5, install `symfony/polyfill-php86` to use the enum.

  ```php
  $books = $orm->books->findAll()->orderBy('title', SortDirection::Descending);
  $books = $orm->books->findAll()->orderBy(['author->name' => SortDirection::Ascending, 'title' => ICollection::DESC_NULLS_LAST]);
  ```

- **Virtual entity properties with PHP 8.4 hooks** - mark a public virtual property with `#[Nextras\Orm\Entity\VirtualEntityProperty]` to register it in Orm metadata without duplicating its type in PHPDoc. It supports entity value access and array export, and is excluded from persistence. Unmarked hooks are not registered. See [entity properties](entity#virtual).

- **`Nextras\Orm\Extension` entry point** - a new abstract class that lets bundled or third-party packages hook into the Orm setup. Override any of the methods you need and register the extension:

  ```php
  class MyExtension extends \Nextras\Orm\Extension
  {
      public function configureModel(IModel $model): void { /* ... */ }
      public function configureRepository(IRepository $repository): void { /* ... */ }
      public function configureMapper(IMapper $mapper): void { /* ... */ }
      public function configureEntityMetadata(EntityMetadata $metadata): void { /* ... */ }
      public function configureEntityPropertyMetadata(
          EntityMetadata $entityMetadata,
          PropertyMetadata $propertyMetadata,
          TypeNode $propertyType,
      ): void { /* ... */ }
  }
  ```

  With the Nette DI bridge, register extensions through the `extensions` option. Each entry may be a class name, a `Nette\DI\Definitions\Statement`, or a `@reference` to an already registered service:

  ```neon
  nextras.orm:
      model: MyApp\Model
      extensions:
          - MyApp\MyExtension
          - @myAlreadyRegisteredExtension
  ```

  The `configureModel`/`configureRepository`/`configureMapper` hooks run when the respective service is instantiated; the `configureEntityMetadata`/`configureEntityPropertyMetadata` hooks run at compile time while entity metadata is parsed (before it is cached).

- **`#[\NoDiscard]` on read-only API** - methods that only compute and return a value are marked with PHP 8.5's `#[\NoDiscard]` attribute; most notably the whole `ICollection` API, but also `IRepository`, `IModel`, `IMapper`, `IEntity` and relationship getters.

  On PHP 8.5 and newer, PHP reports a warning when such a call's return value is thrown away. This catches the classic mistake of treating the immutable collection as a mutable one:

  ```php
  $books = $orm->books->findAll();
  $books->orderBy('title'); // warning: the returned collection is discarded
  $books = $books->orderBy('title'); // correct
  ```

  Intentionally discarding the value is done by the `(void)` cast. On PHP 8.1-8.4 the attribute has no effect.
