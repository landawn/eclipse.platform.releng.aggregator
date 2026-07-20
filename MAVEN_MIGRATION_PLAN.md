• # Explicit Maven Reactor Migration Plan

  ## 1. Objective

  Create one explicit multi-module Maven reactor per Git repository, while retaining the existing top-level
  integration reactor.

  The migration will make reactor membership, lifecycle configuration, and standalone build behavior explicit
  without changing Eclipse/OSGi architecture or moving source files.

  ## 2. Definition of “standard Maven”

  A repository meets the standard when:

  - Its root contains pom.xml, mvnw, mvnw.cmd, .mvn/maven.config, .mvn/extensions.xml, and .mvn/wrapper/maven-
    wrapper.properties.

  - The wrapper pins an exact Maven release and verifies its distribution checksum.
  - Every real bundle, fragment, test bundle, feature, target definition, installable unit, product/repository
    project, documentation project, native payload, and aggregator has an explicit POM.

  - Every leaf module is reachable exactly once from its repository root.
  - The repository root can build from a fresh standalone clone without sibling source repositories.
  - The top-level integration reactor can aggregate all repository reactors without using released Eclipse artifacts
    in place of modules present in the reactor.

  - tycho-build remains enabled for OSGi-aware dependency graph construction, CI-friendly versions, and reactor
    ordering; only pomless model generation is retired.

  - Existing published Maven coordinates and Eclipse metadata identities remain stable.

  ### Packaging rules

  - Projects with Bundle-SymbolicName, fragments, Eclipse extension points, package exports, or inclusion in p2/
    products remain Tycho eclipse-plugin modules.

  - OSGi test bundles use the appropriate eclipse-test-plugin or existing explicitly configured test lifecycle.
  - Features remain eclipse-feature.
  - Directories containing category.xml or product definitions use eclipse-repository where appropriate.
  - Target definitions use eclipse-target-definition.
  - p2 installable units use p2-installable-unit.
  - A directory containing multiple .product files may remain one repository module; a separate POM is not required
    for every product file.

  - A module may use ordinary jar packaging only when it is genuinely non-OSGi and is not installed into p2 or an
    Eclipse product.

  - Native payload packaging will be selected only after an end-to-end pilot proves reactor resolution, product
    assembly, p2 metadata, checksums, and executable permissions.

  ### Explicit non-goals

  The first migration will not:

  - Move sources to src/main/java.
  - Merge bundles into larger JARs.
  - Replace MANIFEST.MF dependencies with Maven dependencies.
  - Normalize established group IDs or artifact IDs.
  - Promote embedded test fixtures into reactor modules.
  - Redesign native build systems.
  - Change test semantics, lifecycle phases, or default skip behavior.
  - Remove pomless support until every replacement path passes its verification gates.

  ## 3. Current scope

  The workspace contains 12 Git submodule repositories plus build projects owned by the integration repository.

  Current planning estimates identify approximately 500 real bundle/feature project roots, about 414 of which rely
  on pomless Tycho. These figures remain provisional because PDE, Equinox, JDT, and platform tests contain many
  nested manifests, feature files, generated targets, and fixture workspaces.

  Additional confirmed facts:

  - Eleven submodule repositories already have root POMs.
  - equinox.binaries has no root POM.
  - None of the 12 submodule repositories currently has Maven Wrapper scripts.
  - Repository Tycho extensions currently use several versions between 4.0.10 and 5.0.0.
  - The integration root and shared parent use Tycho 5.0.1.
  - At least 177 pom.model.property.* settings must be migrated from pomless model generation into explicit POM
    configuration.

  - equinox.binaries contains eight platform-specific launcher-library directories and one multi-platform executable
    payload tree.

  The authoritative module count will be produced by the inventory phase.

  ## 4. Core architecture decisions

  ### 4.1 Repository-local and integration reactors

  Each Git repository owns one repository-local aggregation tree.

  The top-level integration POM aggregates repository root POMs. A leaf module therefore has:

  - Exactly one repository-local owner.
  - Exactly one path from its repository root.
  - Exactly one path from the integration root during a full build.

  “Exactly one reactor” will mean exactly one repository-local ownership path, not that the module is excluded from
  the integration reactor.

  ### 4.2 Parent hierarchy

  eclipse-platform-parent becomes the published shared build contract.

  Each repository root:

  - Inherits from the shared parent.
  - Retains its sibling-relative parent path for integration checkouts.
  - Falls back to a published parent artifact when built from a standalone clone.
  - Provides repository-specific properties and module aggregation.
  - Acts as the parent of its child modules where practical.

  The shared parent will centralize:

  - Java 21 and toolchain requirements.
  - Maven and Tycho minimum-version enforcement.
  - Encoding and reproducibility settings.
  - Tycho and standard Maven plugin management.
  - Compiler, Surefire/Failsafe, Javadoc, Enforcer, API checks, signing, and publication defaults.
  - Dependency and plugin versions.
  - Baseline comparison configuration.
  - CI-friendly version support.

  Plugin executions that are not universally applicable will remain opt-in or module-specific rather than being
  bound indiscriminately to every packaging type.

  ### 4.3 Published bootstrap artifacts

  Standalone builds require two independently resolvable build artifacts:

  1. eclipse-platform-parent
  2. eclipse-sdk-prereqs target definition

  Both will use immutable published versions. Snapshot publication may be retained for development, but release and
  CI builds must pin an exact, reproducible version.

  A parent or prerequisite-target change must be published before downstream repository POMs adopt it.

  ### 4.4 Target-platform modes

  Two explicit dependency-resolution modes will replace the overloaded build-individual-bundles behavior.

  #### Standalone mode

  Activated by default when aggregatorBuild is absent.

  It includes:

  - The published prerequisite target definition.
  - A pinned released or current-train Eclipse SDK p2 repository.
  - No sibling source dependency.
  - tycho.localArtifacts=ignore in CI.

  #### Integration mode

  Activated by the top-level .mvn/maven.config using:

  -DaggregatorBuild=true

  It includes:

  - The prerequisite target definition.
  - All source modules in the integration reactor.
  - No released Eclipse SDK repository capable of masking reactor modules.
  - tycho.localArtifacts=ignore.

  The plan will preserve the existing behavior until both replacement modes pass.

  ### 4.5 Maven and Tycho versions

  The initial standardized toolchain will be:

  - JDK 21.
  - Maven 3.9.16.
  - Tycho 5.0.3.

  Maven 3.9.16 and Tycho 5.0.3 were the current stable releases at the time of this plan. Maven releases
  (https://maven.apache.org/download.cgi), Tycho releases (https://github.com/eclipse-tycho/tycho/releases)

  Version changes will occur in a dedicated foundation PR before explicit-POM conversion begins.

  Each .mvn/maven.config will define:

  -Dtycho-version=5.0.3
  -Dtycho.localArtifacts=ignore

  Each .mvn/extensions.xml will reference:

  <extension>
    <groupId>org.eclipse.tycho</groupId>
    <artifactId>tycho-build</artifactId>
    <version>${tycho-version}</version>
  </extension>

  Repository-specific maven.config and jvm.config entries remain permitted but must be documented and validated
  against the shared core configuration.

  ### 4.6 Coordinate policy

  The migration will:

  - Preserve all existing published Maven GAVs.
  - Preserve bundle symbolic names and bundle versions.
  - Preserve feature, product, and installable-unit identities.
  - Preserve independent per-bundle versioning.
  - Map .qualifier and -SNAPSHOT consistently without imposing one version on the whole reactor.
  - Standardize coordinates only for new or previously unpublished aggregators and native payloads.
  - Validate explicit POM identity and version against the authoritative Eclipse metadata.

  ## 5. Authoritative inventory

  ### 5.1 Inventory artifacts

  The integration repository will contain:

  - A hand-maintained classification and exclusion policy.
  - A deterministically generated inventory.
  - A validator that regenerates the inventory and fails on drift.

  Suggested files:

  build/reactor-policy.yaml
  build/reactor-inventory.json
  build/validate-reactors.*

  ### 5.2 Inventory fields

  For every detected project or fixture, record:

  - Repository.
  - Relative path.
  - Repository-local reactor owner.
  - Project classification.
  - Whether it is a real module, aggregator, fixture, generated output, or resource.
  - Fixture owner and exclusion reason.
  - Explicit POM status.
  - Current reactor membership.
  - Intended reactor membership.
  - Maven packaging.
  - Maven group ID, artifact ID, and version.
  - Coordinate publication status.
  - Bundle symbolic name and bundle version.
  - Feature, product, repository, target, or installable-unit identity.
  - Authoritative identity metadata file.
  - Source directories and test-source directories.
  - Platform filters and os/ws/arch.
  - Required JDK and native toolchains.
  - Default/profile/platform activation.
  - Test harness, suite class, UI-thread, and display requirements.
  - Current test-skip behavior.
  - TCK requirements.
  - Signing and API-analysis exceptions.
  - All pom.model.property.* values and their explicit-POM destination.
  - Native payload inputs, checksums, expected permissions, and consumers.
  - Baseline artifact and test expectations.

  ### 5.3 Detection rules

  The generator will inspect, at minimum:

  - pom.xml
  - META-INF/MANIFEST.MF
  - feature.xml
  - category.xml
  - *.product
  - *.target
  - p2.inf and installable-unit metadata
  - bnd.bnd and BND workspace markers
  - build.properties
  - .classpath
  - Native binary and source markers
  - Existing reactor module declarations

  Generated directories such as target, compiled output directories, and materialized product workspaces will be
  ignored.

  ### 5.4 Inventory invariants

  CI will fail when:

  - A real project has no repository-local owner.
  - A project is reachable more than once.
  - A fixture is added to a reactor without an explicit reclassification.
  - A real module is incorrectly classified as a fixture.
  - A POM identity or version disagrees with Eclipse metadata.
  - A pom.model.property.* setting has no migration disposition.
  - A platform-specific module has no activation or release-build policy.
  - A module disappears under all supported profile combinations.
  - The integration reactor cannot reach every required release artifact.

  The validator must evaluate the union of supported profile/platform configurations, not only the host’s default
  activation.

  ## 6. Baseline capture

  Before changing the toolchain or generating POMs:

  1. Run the existing full pomless integration build from a clean checkout.
  2. Use a fixed build qualifier and controlled locale/timezone.
  3. Capture Maven and JDK versions.
  4. Record every reactor project and its effective packaging.
  5. Archive test reports and test-suite counts.
  6. Record produced Maven artifacts.
  7. Record bundle and feature manifests.
  8. Record normalized p2 metadata.
  9. Record product archive file lists, sizes, and permissions.
  10. Record native payload hashes.
  11. Record signing inputs separately from unsigned artifact contents.
  12. Record build duration and peak memory for future regression comparison.

  Create comparison tooling before the first migration pilot.

  Expected differences such as timestamps, signatures, and ZIP entry ordering must be normalized explicitly rather
  than ignored wholesale.

  ## 7. Foundation migration

  The foundation will be delivered separately from bulk POM creation.

  ### Deliverables

  - Maven Wrapper in the integration root and every Git repository.
  - Exact Maven distribution version and SHA-256 verification.
  - Standardized .mvn/extensions.xml.
  - Standardized core .mvn/maven.config.
  - Standardized Tycho version.
  - JDK 21 enforcement and toolchain validation.
  - Published shared parent.
  - Published prerequisite target definition.
  - Explicit standalone and integration target modes.
  - Inventory validator bound to the integration root’s validate lifecycle.
  - A full unchanged pomless build passing on the new toolchain.

  Pomless support remains active after this phase.

  ## 8. Representative pilots

  Bulk generation will not start until every relevant lifecycle has a proven template.

  ### Required pilots

  1. Ordinary Maven JAR
     Use only an actual non-OSGi production module identified by the inventory. If none exists, omit this pilot.

  2. OSGi bundle
     Use org.eclipse.equinox.common or a similarly small bundle.

  3. Nested OSGi module
     Include a case such as org.eclipse.osgi/supplement.

  4. Fragment with platform filter
     Include an Equinox launcher or SWT fragment.

  5. Native payload and consumer
     Package one equinox.binaries payload and consume it through the executable feature.

  6. OSGi test bundle
     Include a headless test and verify lifecycle phase and suite selection.

  7. UI test bundle
     Include a JFace/UI test with display, UI harness, and UI-thread requirements.

  8. Feature
     Convert a representative Eclipse feature.

  9. Target definition
     Validate eclipse-sdk-prereqs as an explicit eclipse-target-definition.

  10. Product/p2 repository
     Include product publication, repository assembly, installation from the resulting repository, and multiple-
     product handling where applicable.

  11. Documentation bundle
     Verify documentation generation, indexing, and packaged content.

  12. TCK or opt-in test module
     Verify that explicit POM conversion preserves opt-in behavior.

  13. Pomless-property-heavy module
     Include OS properties, test-suite selection, API-analysis exceptions, or signing exceptions.

  ### Pilot gates

  Each pilot must pass:

  - Standalone build from a fresh clone and fresh Maven local repository.
  - Integration build from the top-level reactor.
  - -pl <module> -am.
  - Identity and version validation.
  - Artifact-content comparison.
  - Manifest and p2 metadata comparison.
  - Test-suite and lifecycle comparison.
  - Source-bundle comparison.
  - Reproducibility comparison.
  - No source relocation.
  - No dependency duplication between POM and manifest.

  Pilot POMs become the templates used by the generator.

  ## 9. POM generation and migration rules

  ### 9.1 Templates

  Maintain explicit templates for:

  - Repository root aggregator.
  - Logical sub-aggregator.
  - Ordinary Java JAR.
  - OSGi bundle.
  - OSGi fragment.
  - OSGi test bundle.
  - Eclipse feature.
  - Eclipse repository/product project.
  - Target definition.
  - p2 installable unit.
  - Documentation bundle.
  - BND project, if present.
  - Native payload module.

  ### 9.2 Generation rules

  Generated POMs will:

  - Inherit from the repository root or approved logical parent.
  - Preserve published GAVs.
  - Derive and validate identity/version from authoritative metadata.
  - Declare the exact Tycho packaging.
  - Preserve existing nonstandard source directories.
  - Migrate all relevant pomless-generated properties.
  - Avoid ordinary Maven dependencies that duplicate OSGi requirements.
  - Include module-specific plugin configuration only when needed.
  - Be deterministic and idempotent.
  - Carry a marker indicating whether they are generated or exception-maintained.

  Mechanical generation and semantic exceptions should be separate commits or PRs.

  ### 9.3 Fixture handling

  Embedded test workspaces and fixture bundles:

  - May retain fixture-local POMs if their test harness requires them.
  - Are not listed in repository reactor modules.
  - Are classified as resources with an owning test module.
  - Are copied or invoked only by their owning tests.
  - Must not be discovered through directory-name heuristics alone.

  ## 10. Native artifact model

  The native pilot will decide the final artifact model.

  ### Equinox binaries

  Treat the repository as:

  - Eight launcher-library payloads.
  - One multi-platform executable payload tree.

  Do not assume these must become nine identical modules.

  For every consumable payload, define:

  - Maven coordinates.
  - Primary versus attached artifact strategy.
  - OS/WS/architecture classifier, if used.
  - Source directory.
  - SHA-256 digest manifest.
  - Expected executable modes.
  - Consumer module.
  - Unpack phase and destination.
  - p2 root-file mapping.
  - Standalone and reactor resolution behavior.

  ### SWT

  Preserve the existing distinction:

  - Prebuilt platform fragments may be built for all supported platforms.
  - Host-specific native compilation and tests are platform-activated.
  - Release builds assemble all required fragments.
  - Restricting fragment modules to the host OS requires explicit product-equivalence proof.

  ### Native verification

  Native completion requires:

  - Every supported OS/architecture represented.
  - Byte-identical payloads where no rebuild is intended.
  - Preserved Unix executable modes.
  - Correct macOS application layout.
  - Correct Windows launcher naming.
  - Correct p2 filters and root-file metadata.
  - Successful product launch smoke tests on supported platforms.

  ## 11. Repository conversion order

  Conversion proceeds in dependency order after the pilots pass.

  ### 1. equinox.binaries

  - Add root POM, wrapper, and .mvn.
  - Implement the proven native payload model.
  - Publish consumable artifacts.
  - Preserve digests and permissions.
  - Do not remove filesystem consumption until artifact-based consumption passes.

  ### 2. equinox

  - Convert runtime bundles and fragments.
  - Convert launcher modules and executable feature consumption.
  - Convert tests and features.
  - Preserve nested org.eclipse.osgi/supplement.
  - Migrate TCK properties.
  - Keep TCK opt-in.
  - Preserve platform filters and optional dependencies.

  ### 3. eclipse.platform.swt

  - Convert bundle and binary-fragment aggregators.
  - Convert examples, features, and tests.
  - Preserve all-platform fragment assembly.
  - Preserve host-specific native-test profiles.
  - Verify native and Java source-sharing behavior.

  ### 4. eclipse.platform

  Retain logical sub-aggregators for:

  - Runtime.
  - Resources.
  - Team.
  - Debug.
  - User assistance.
  - Terminal.
  - Ant.
  - Update.
  - Platform features.

  Convert children by area and migrate all test-suite/UI-harness properties.

  ### 5. eclipse.platform.ui

  Split into reviewable areas:

  - Core bundles.
  - e4 bundles.
  - Workbench bundles.
  - Tests.
  - Examples.
  - Features/products.

  Preserve UI harness, UI-thread, display, API-analysis, signing, and expensive-test behavior.

  ### 6. eclipse.jdt.core and eclipse.jdt.core.binaries

  - Convert production bundles and test bundles.
  - Preserve JDT annotation and batch compiler as OSGi modules.
  - Separate reactor modules from JCL stubs, compiler workspaces, and binary fixtures.
  - Retain independently published artifacts and coordinates.
  - Convert repository modules where applicable.

  ### 7. eclipse.jdt.debug, eclipse.jdt.ui, and eclipse.jdt

  - Convert launcher fragments and Java-agent packaging.
  - Convert production and UI test bundles.
  - Convert examples and features.
  - Assemble the final JDT feature reactor last.

  ### 8. equinox.p2

  - Convert bundles.
  - Convert tests.
  - Convert features.
  - Convert product/repository projects.
  - Validate p2 metadata and director installation.
  - Preserve product-specific lifecycle configuration.

  ### 9. eclipse.pde

  Convert by area:

  - API tools.
  - DS.
  - UI.
  - e4 tools.
  - Build.
  - Features.
  - Documentation.
  - Tests.

  Explicitly classify and exclude nested API-tool, build, and fixture projects from reactor discovery.

  ### 10. Aggregator-owned projects

  Convert:

  - eclipse.platform.common.
  - Releng bundles and features.
  - Prerequisite SDK target.
  - Products and repositories.
  - Publishing and signing projects.
  - Tycho Eclipse builder repositories.

  Finish with top-level integration and release assembly.

  ## 12. Dependency behavior

  ### OSGi modules

  - META-INF/MANIFEST.MF remains authoritative for package and bundle dependencies.
  - Do not mirror Import-Package, Require-Bundle, optional imports, or fragment hosts as approximate Maven
    dependencies.

  - Preserve split packages, re-export rules, execution environments, optional requirements, and target filters.
  - Use the Tycho dependency graph for reactor ordering and -am.

  ### Ordinary Maven modules

  - Use normal Maven dependencies and dependency management.
  - Use explicit source directories until any later source-layout migration.
  - Do not add OSGi metadata merely to fit the reactor.

  ### Cross-repository development

  - Integration builds use source modules.
  - Standalone builds use a pinned released or current-train p2 baseline.
  - A downstream standalone build that needs an unreleased upstream change may require a published train/staging
    repository.

  - Such coordination must not depend on a sibling source checkout.

  ## 13. CI migration

  ### Repository CI

  Each repository will run from a fresh clone:

  ./mvnw --version
  ./mvnw -N validate
  ./mvnw clean verify -DskipTests
  ./mvnw clean verify

  -N validate is retained only because the repository root will bind the inventory/reactor validator. It is not
  considered module validation by itself.

  CI will additionally:

  - Use a fresh or isolated Maven local repository for standalone verification.
  - Set tycho.localArtifacts=ignore.
  - Test representative -pl <module> -am selections.
  - Assert expected module and test counts.
  - Upload normalized artifact-comparison reports.
  - Verify wrapper checksums.
  - Check generated inventory/POM drift.

  ### Platform matrix

  Run appropriate combinations for:

  - Linux x86_64 and supported additional Linux architectures.
  - Windows x86_64 and aarch64.
  - macOS x86_64 and aarch64.
  - SWT native tests.
  - Equinox launcher/native tests.
  - UI/display-dependent tests.
  - TCK profiles.
  - Expensive performance or product tests.
  - Release-all native and product assembly.

  Not every repository runs every matrix entry; required jobs come from the inventory.

  ### Integration CI

  The top-level build will:

  - Use its own wrapper and top-level .mvn.
  - Set aggregatorBuild=true.
  - Verify every repository-local reactor is reachable exactly once.
  - Build all source modules without released Eclipse artifacts masking them.
  - Assemble SDK products and p2 repositories.
  - Compare Maven and p2 artifacts with the baseline.
  - Install products from the generated repository.
  - Run API-baseline checks.
  - Verify signing inputs and resulting metadata.
  - Exercise publication in a staging repository before production release.

  ## 14. Completion gates

  A repository is complete only when:

  - Its root has an explicit POM, wrapper, and standardized .mvn.
  - A fresh standalone clone builds without sibling repositories.
  - The published parent and prerequisite target resolve from a clean local repository.
  - -pl <module> -am works for representative ordinary and OSGi modules.
  - Every real module has one repository-local owner.
  - Every required module is reachable exactly once from the integration root.
  - Fixtures are excluded and have explicit owners.
  - Every migrated pomless property has equivalent explicit configuration.
  - POM identity and version match authoritative Eclipse metadata.
  - Bundle identities, exports, imports, fragments, and platform filters match.
  - Features, products, and p2 contents match.
  - Unit, integration, TCK, and UI tests retain their suites and lifecycle phases.
  - Native artifacts exist for every supported platform and preserve permissions.
  - Artifact and build-time regressions remain within agreed limits.
  - Two unsigned clean builds are reproducible under the controlled qualifier.
  - Source files have not moved during this migration.

  The overall migration is complete only when:

  - The full integration build passes.
  - SDK products and p2 repositories are equivalent to the baseline.
  - Maven publication is equivalent.
  - Product installation and launch smoke tests pass.
  - API and signing metadata pass.
  - Pomless model generation and obsolete selection profiles have been removed.
  - Standalone and integration documentation is published.

  ## 15. Rollout and PR structure

  Expected delivery is approximately 25–30 reviewable PRs:

  1. Definitions, baseline tooling, and equivalence policy.
  2. Maven Wrapper and Tycho standardization.
  3. Inventory generator and validator.
  4. Published parent and prerequisite-target bootstrap.
  5. Lifecycle pilot templates.
  6. Native consumer pilot.
  7. equinox.binaries.
     8–9. equinox.

  8. SWT.
     11–13. Platform areas.
     14–16. Platform UI areas.
     17–18. JDT core and binaries.
     19–20. JDT debug, UI, and final JDT features.
     21–22. Equinox p2.
     23–25. PDE areas.
     26–27. Aggregator-owned projects.

  9. Full integration and artifact equivalence.
  10. CI/release cutover.
  11. Pomless/profile cleanup and documentation.

  Each PR should:

  - Be independently buildable.
  - Preserve compatibility with not-yet-migrated modules.
  - Separate generated changes from semantic exceptions.
  - Include inventory deltas.
  - Include standalone and integration results.
  - Avoid source relocation or unrelated cleanup.
  - Update the top-level submodule pointer only after the repository PR passes.

  Conventional source-directory moves, if still desirable, become a separate optional project after this migration
  is complete.