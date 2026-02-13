# Old OVE
- Project launcher is retiring because it is old hardware manager + asset manager, and old hardware manager is retired
- Asset launcher is using the old renderer, would be fine as long as the old renderer is not retiring
- ove-ui is a micro frontend for api calls (still in use)
- ove-apps: renderer for different data types (still in use)
- ove: for legacy rendering (still in use)
- For asset manager and OVE, security support (e.g., modern TLS or private signing authorities) was added to the legacy OVE system by overriding files inside the Docker runtime, rather than updating the original codebase. They are documented in the Docker compose.yaml files for these specific services in the infra instance config section of the repo.
- Old renderer services are the core service, each ove-apps and the ui-launcher, they are all running on do-ove machine, but can't be public because not requiring authentication.

# OVE Components

## 1. Active Core Components

- Renderer (Current Version – Web-Based)
  - The actively used renderer.
  - Based on a newer web-based framework (post C# version in ove-asset-services).
  - This is the version currently in use.

- Core Servive
  - Represents the current and future system design.
  - Excludes legacy managers (Asset Manager, Hardware Manager, Project Launcher).
  - Integrates with required external services.

- OVE Apps
  - Still kept around.
  - Part of the legacy renderer ecosystem but still relevant.
  - Status: Retained.

- UI Launcher (Renderer-related)
  - Used to launch renderer UI instances.
  - Can be opened pre-populated via the Asset Manager (legacy integration).
  - Still required for renderer workflows.
  - No authentication, can launch by anyone, via renderer api as well
  - So next-ove is a authenticated and improved version of this frontend

## 2. External Dependencies 

- MinIO
  - S3-compatible object storage service.
  - Used for asset/media storage.
  - Runs as part of external services (Docker-based).
  - Status: In use.

- Database
  - Provides persistent storage for application data.
  - Status: In use.

- Opevidu
  - Provides video calls and screen sharing functionality.
  - Status: In use.

- Twaris (SVG Rendering Service)
  - Used for rendering SVG files.
  - Delivered via Docker container.
  - Strong instruction: Do not configure or modify.
  - Browser nowadays handles most SVG rendering natively.
  - Prefer loading SVGs via HTML OVE app instead.
  - Legacy component, minimal ownership.
  - Exists but should not be touched.

- External Services Bundle
  - Contains MinIO, Database, Openvidu, Twaris.
  - Deployed and managed via Docker containers.
  - Should not require manual configuration.
  - Status: Active infrastructure layer.

## 3. Deprecated / Being Sunset

- ove-editor
  - The foundational basis of the current project editor.
  - Represents the early implementation of the visual editing concept.
  - Status: Historically important, basis of current system.

- Asset Manager
  - Manages assets.
  - Can launch the UI Launcher pre-populated.
  - Not directly related to renderer UI launcher logic.
  - Will remain temporarily until asset migration and training are completed.
  - Status: Being phased out after Sanjeev is ready for next-ove.

- Hardware Manager
  - Excluded from new architecture.
  - Status: Being sunset.

- Project Launcher (Asset manager + Hardware manager)
  - Not included in new architecture.
  - Status: Being sunset.

- Asset Services (ove-asset-services Repo)
  - Likely part of the original C# renderer.
  - Not updated since 2019.
  - Believed to have been sunset ~7 years ago.
  - Not used.

- OVE-Services
  - Not used.
  - Legacy.

- OVE-Install
  - Not used.
  - Legacy.

- SDKs
  - Not used.
  - Legacy.

- OVE External Services (Old Repo)
  - Not used (distinct from current infrastructure services).
  - Legacy.

## 4. SVG Rendering Guidance

- Do not use the SVG-specific rendering application.
- Load SVG files using the HTML OVE app.
- Prefer browser-native rendering over distributed or abstract SVG rendering solutions.

# Standalone Components (could be integrated into next-ove monorepo)

- Maps Cache
  - Only used by Maps applications.
  - Configured via map layers argument in the OVE-Apps-Maps package.
  - Not deeply integrated into the core architecture.
  - Future improvement: integrate into Next OVE
  - Status: Active

- Socket Broker
  - Used by some very old demos.
  - Demos call it directly.
  - Not centrally configured.
  - May be specified via URL parameter or hardcoded in HTML.
  - Possibly tied to demos being retired.
  - Status: Legacy, limited usage.

- DO Serverless Demos Integration
  - Very lightweight service running on the demos machine.
  - Acts as an intermediary that manages starting and stopping demos.
  - In the editor, assets point to a specific demo, and this layer manages it.
  - Demos can also be accessed directly via their HTML page.
  - Currently exposes an unauthenticated HTML route.
  - Authentication is likely supported but disabled due to integration with the old platform (which lacks proper account/auth support).
  - Could be integrated into Next OVE to inherit proper authentication and tighter system integration.
  - Status: Active
