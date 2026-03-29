# LOCATION MANAGEMENT SYSTEM
## Complete Technical Specification
### 6-Person Development Team - Revised Structure

**Version 2.0 - New Team Structure Edition**  
**January 2026**

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Team Structure & Responsibilities](#2-team-structure--responsibilities)
3. [Backend Architecture](#3-backend-architecture)
4. [Mobile Architecture](#4-mobile-architecture)
5. [Integration & Dependencies](#5-integration--dependencies)
6. [Detailed Member Specifications](#6-detailed-member-specifications)
7. [API Contract](#7-api-contract)
8. [Database Schema](#8-database-schema)
9. [Development Timeline](#9-development-timeline)
10. [Testing Requirements](#10-testing-requirements)
11. [Critical Integration Points](#11-critical-integration-points)

---

## 1. PROJECT OVERVIEW

### 1.1 System Description

A distributed location management application where:
- Users store geographic locations (GPS + metadata)
- Locations are organized into tag-based collections
- Data can be shared across users via tokens (no accounts needed)
- Mobile app aggregates data from multiple server instances
- Works offline with local caching and sync queue

### 1.2 Key Technologies

**Backend:**
- Spring Boot (Java 17+)
- H2 Embedded Database
- Spring Security + JWT tokens
- Maven build system

**Mobile:**
- Android (Kotlin)
- Jetpack Compose (UI)
- Room Database (local storage)
- Coroutines (async operations)
- OsmDroid (map library)
- FusedLocationProvider (GPS)

### 1.3 Architecture Philosophy

```
┌─────────────────────────────────────────────────────────┐
│                    MOBILE CLIENT                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐       │
│  │ M3: UI     │  │ M4: Map    │  │ M6: Multi  │       │
│  │ (Screens)  │  │ (GPS)      │  │ (Servers)  │       │
│  └────────────┘  └────────────┘  └────────────┘       │
│         │              │                  │             │
│         └──────────────┼──────────────────┘             │
│                        │                                │
│                 ┌──────▼───────┐                        │
│                 │ M5: Data     │                        │
│                 │ (Room DB)    │                        │
│                 └──────────────┘                        │
│                        │                                │
└────────────────────────┼────────────────────────────────┘
                         │ REST API
            ┌────────────┼────────────┐
            ▼            ▼            ▼
    ┌───────────┐  ┌───────────┐  ┌───────────┐
    │ SERVER 1  │  │ SERVER 2  │  │ SERVER 3  │
    │ ┌───────┐ │  │ ┌───────┐ │  │ ┌───────┐ │
    │ │  M1:  │ │  │ │  M1:  │ │  │ │  M1:  │ │
    │ │  API  │ │  │ │  API  │ │  │ │  API  │ │
    │ │ +Auth │ │  │ │ +Auth │ │  │ │ +Auth │ │
    │ └───────┘ │  │ └───────┘ │  │ └───────┘ │
    │ ┌───────┐ │  │ ┌───────┐ │  │ ┌───────┐ │
    │ │  M2:  │ │  │ │  M2:  │ │  │ │  M2:  │ │
    │ │  DB + │ │  │ │  DB + │ │  │ │  DB + │ │
    │ │Export │ │  │ │Export │ │  │ │Export │ │
    │ └───────┘ │  │ └───────┘ │  │ └───────┘ │
    └───────────┘  └───────────┘  └───────────┘
```

---

## 2. TEAM STRUCTURE & RESPONSIBILITIES

### 2.1 Backend Team (2 people)

#### **MEMBER 1: Core API + Authentication**
**Workload:** 45-50 hours  
**Role:** Backend lead, API gateway, security

**Responsibilities:**
- REST API implementation (all endpoints)
- Spring Security configuration
- JWT token generation & validation
- ACL middleware (permission checking)
- Position tracking endpoints
- HTTP caching (ETag, Last-Modified)

**Deliverables:**
- Working REST API with all CRUD operations
- Token-based authentication system
- Documented API endpoints (Postman collection)

---

#### **MEMBER 2: Database + Export/Import**
**Workload:** 45-50 hours  
**Role:** Data specialist, file processing

**Responsibilities:**
- Database schema design (6 tables)
- Search functionality (keyword, tags, proximity)
- Collection logic (tag-based grouping)
- GPX/KML/GeoJSON export
- GPX/KML/GeoJSON import
- Query optimization

**Deliverables:**
- Complete database schema with migrations
- Search with filters working
- Import/export in 3 formats
- Proximity search (Haversine distance)

---

### 2.2 Mobile Team (4 people)

#### **MEMBER 3: UI Lead - All Screens**
**Workload:** 50-55 hours  
**Role:** Frontend lead, user experience

**Responsibilities:**
- Android project setup (Kotlin + Compose)
- Navigation system (NavHost)
- All screens implementation:
  - Location list (LazyColumn)
  - Location detail view
  - Create/edit form
  - Search & filters screen
  - Settings screen
  - Server management screen (add/edit/delete servers)
  - Token management screen (view/copy/delete tokens)
  - **Authentication UI (token input/storage)**
- Material Design 3 theming
- Loading & error states
- Empty states
- **Token storage in SharedPreferences (per server)**

**Deliverables:**
- Complete UI with all screens
- Smooth navigation flow
- Professional design (Material 3)
- Token input and management UI

---

#### **MEMBER 4: Map & GPS**
**Workload:** 50-55 hours  
**Role:** Geolocation specialist

**Responsibilities:**
- OpenStreetMap integration (osmdroid library)
- Display markers on map
- Marker clustering (performance for 100+ markers)
- Popup info window on marker tap
- Current position (blue dot indicator)
- GPS permissions handling
- Location Service (FusedLocationProvider)
- Background location updates
- Send position updates to server
- Battery optimization

**Deliverables:**
- Interactive map with all locations
- Working GPS tracking
- Background position updates to server

**Critical Note:**
- osmdroid uses old Android Views
- Must use `AndroidView` composable to embed in Compose
- Research this on Day 1!

---

#### **MEMBER 5: Local Data & Offline Sync**
**Workload:** 50-55 hours  
**Role:** Data persistence specialist

**Responsibilities:**
- Room Database setup (entities, DAOs, migrations)
- Cache locations locally
- Offline operation queue (create/update/delete)
- Detect online/offline state (NetworkCallback)
- Sync service (process queue when online)
- Conflict resolution (last-write-wins)
- Cache map tiles (optional)
- Retry failed operations
- Single Source of Truth pattern

**Deliverables:**
- Working offline mode
- Reliable sync when back online
- Local cache for all data

**Critical Architecture Decision:**
```kotlin
// ALL data flows through Room DB
Server (M6) → M5 stores in Room → M3 reads from Room
              ↑
              │
M3 creates → M5 stores in Room → M5 syncs to Server
```

---

#### **MEMBER 6: Aggregator (Multi-Server)**
**Workload:** 50-55 hours  
**Role:** Network orchestration specialist

**Responsibilities:**
- Server configuration storage (URL + Token)
- **Token validation and attachment to API requests**
- **HTTP interceptor to add Authorization header**
- Add/Remove/Test servers UI logic
- Parallel requests to multiple servers:
  - Kotlin Coroutines (async/await)
  - Timeout handling (5s per server)
  - Error handling per server (don't block others)
  - **Handle 401/403 errors (invalid token)**
- Merge results from multiple servers:
  - Remove duplicates (by ID)
  - Tag each location with source server
  - Handle conflicts (same ID, different data)
- UI indicators:
  - Color-code locations by source
  - Server status indicators (connected/disconnected/unauthorized)
  - Sync status per server
- Quick-add widget (optional stretch goal)

**Deliverables:**
- Multi-server configuration system
- Data aggregation from multiple sources
- Conflict resolution strategy
- **Token-based authentication for all API calls**

**Critical Architecture Rule:**
```kotlin
// M6 fetches from servers → passes to M5 to store
// M6 does NOT store data itself!

suspend fun fetchFromAllServers() {
    val results = servers.map { server ->
        async { fetchFromServer(server) }
    }.awaitAll()
    
    // Pass to M5 to store
    localDataRepo.saveLocations(results.flatten())
}
```

---

## 3. BACKEND ARCHITECTURE

### 3.1 Project Structure (Member 1 & 2)

```
backend/
├── src/main/java/com/locationmanager/
│   ├── LocationManagerApplication.java   (M1: main class)
│   ├── controller/
│   │   ├── LocationController.java       (M1: CRUD endpoints)
│   │   ├── CollectionController.java     (M2: collections)
│   │   ├── SearchController.java         (M2: search)
│   │   ├── ExportController.java         (M2: export)
│   │   ├── ImportController.java         (M2: import)
│   │   ├── TokenController.java          (M1: token mgmt)
│   │   └── PositionController.java       (M1: GPS tracking)
│   ├── service/
│   │   ├── LocationService.java          (M1: business logic)
│   │   ├── CollectionService.java        (M2: collections)
│   │   ├── SearchService.java            (M2: search logic)
│   │   ├── ExportService.java            (M2: GPX/KML/GeoJSON)
│   │   ├── ImportService.java            (M2: parsing)
│   │   ├── TokenService.java             (M1: JWT)
│   │   └── ACLService.java               (M1: permissions)
│   ├── repository/
│   │   ├── LocationRepository.java       (M2: JPA)
│   │   ├── TagRepository.java            (M2: JPA)
│   │   ├── TokenRepository.java          (M1: JPA)
│   │   ├── ACLRepository.java            (M1: JPA)
│   │   ├── PositionRepository.java       (M1: JPA)
│   │   └── Custom queries                (M2: complex queries)
│   ├── model/
│   │   ├── Location.java                 (M2: entity)
│   │   ├── Tag.java                      (M2: entity)
│   │   ├── Token.java                    (M1: entity)
│   │   ├── ACLEntry.java                 (M1: entity)
│   │   ├── Position.java                 (M1: entity)
│   │   └── LocationTag.java              (M2: join table)
│   ├── security/
│   │   ├── SecurityConfig.java           (M1: Spring Security)
│   │   ├── TokenAuthFilter.java          (M1: JWT filter)
│   │   └── ACLInterceptor.java           (M1: permission check)
│   └── util/
│       ├── DistanceCalculator.java       (M2: Haversine)
│       ├── GPXParser.java                (M2: GPX parsing)
│       ├── KMLParser.java                (M2: KML parsing)
│       └── GeoJSONParser.java            (M2: GeoJSON)
├── src/main/resources/
│   ├── application.properties            (Both: config)
│   └── schema.sql                        (M2: if needed)
└── pom.xml                               (Both: dependencies)
```

### 3.2 Member 1 & 2 Integration Contract

**WHO DOES WHAT:**

| Task | Owner | Uses From Other |
|------|-------|-----------------|
| Create `Location` entity | M2 | - |
| Create `LocationRepository` | M2 | - |
| Create `LocationService.create()` | M1 | M2's repository |
| Create `POST /api/locations` endpoint | M1 | M1's service |
| Create search logic | M2 | M2's repository |
| Expose `GET /api/search` endpoint | M1 | M2's service |
| Generate JWT tokens | M1 | - |
| Validate tokens (filter) | M1 | - |
| Check permissions (ACL) | M1 | M1's ACL repository |
| Calculate proximity | M2 | M2's distance util |

**INTEGRATION POINTS:**

1. **M1 calls M2's services:**
   ```java
   // In LocationController (M1)
   @Autowired
   private SearchService searchService; // M2's service
   
   @GetMapping("/api/search")
   public List<Location> search(@RequestParam String query) {
       return searchService.searchByKeyword(query);
   }
   ```

2. **M2 uses M1's auth (indirectly):**
   ```java
   // In CollectionController (M2)
   @GetMapping("/api/collections/{id}")
   public Collection getCollection(@PathVariable Long id) {
       // M1's SecurityFilter already validated token
       // M1's ACLInterceptor already checked permissions
       return collectionService.getById(id);
   }
   ```

---

## 4. MOBILE ARCHITECTURE

### 4.1 Project Structure (Members 3, 4, 5, 6)

```
mobile/
├── app/src/main/java/com/locationmanager/
│   ├── MainActivity.kt                   (M3: entry point)
│   ├── LocationApp.kt                    (M3: Compose app)
│   ├── ui/
│   │   ├── theme/
│   │   │   ├── Theme.kt                  (M3: Material 3)
│   │   │   ├── Color.kt                  (M3)
│   │   │   └── Type.kt                   (M3)
│   │   ├── navigation/
│   │   │   └── NavGraph.kt               (M3: routes)
│   │   ├── screens/
│   │   │   ├── LocationListScreen.kt     (M3)
│   │   │   ├── LocationDetailScreen.kt   (M3)
│   │   │   ├── LocationFormScreen.kt     (M3)
│   │   │   ├── SearchScreen.kt           (M3)
│   │   │   ├── MapScreen.kt              (M4: map integration)
│   │   │   ├── SettingsScreen.kt         (M3)
│   │   │   └── ServerManagementScreen.kt (M3)
│   │   ├── components/
│   │   │   ├── LocationCard.kt           (M3)
│   │   │   ├── TagChip.kt                (M3)
│   │   │   ├── LoadingIndicator.kt       (M3)
│   │   │   ├── ErrorView.kt              (M3)
│   │   │   └── MapView.kt                (M4: OSM wrapper)
│   │   └── viewmodels/
│   │       ├── LocationViewModel.kt      (M3: UI state)
│   │       ├── MapViewModel.kt           (M4: map state)
│   │       ├── SearchViewModel.kt        (M3: search state)
│   │       └── ServerViewModel.kt        (M6: multi-server)
│   ├── data/
│   │   ├── local/
│   │   │   ├── AppDatabase.kt            (M5: Room DB)
│   │   │   ├── dao/
│   │   │   │   ├── LocationDao.kt        (M5)
│   │   │   │   ├── ServerDao.kt          (M6: server configs)
│   │   │   │   └── SyncQueueDao.kt       (M5: offline queue)
│   │   │   └── entities/
│   │   │       ├── LocationEntity.kt     (M5)
│   │   │       ├── TagEntity.kt          (M5)
│   │   │       ├── ServerEntity.kt       (M6)
│   │   │       └── SyncOperation.kt      (M5)
│   │   ├── remote/
│   │   │   ├── ApiService.kt             (M6: Retrofit interface)
│   │   │   ├── dto/
│   │   │   │   ├── LocationDto.kt        (M6)
│   │   │   │   └── TokenDto.kt           (M6)
│   │   │   └── ServerClient.kt           (M6: per-server)
│   │   └── repository/
│   │       ├── LocationRepository.kt     (M5: SINGLE SOURCE OF TRUTH)
│   │       ├── SyncRepository.kt         (M5: offline sync)
│   │       └── ServerRepository.kt       (M6: multi-server)
│   ├── domain/
│   │   ├── models/
│   │   │   ├── Location.kt               (All: shared model)
│   │   │   ├── Tag.kt                    (All)
│   │   │   └── Server.kt                 (M6)
│   │   └── usecases/
│   │       ├── GetLocationsUseCase.kt    (M5)
│   │       ├── SaveLocationUseCase.kt    (M5)
│   │       └── SyncAllServersUseCase.kt  (M6)
│   ├── service/
│   │   ├── LocationTrackingService.kt    (M4: background GPS)
│   │   ├── SyncService.kt                (M5: background sync)
│   │   └── NetworkMonitor.kt             (M5: online/offline)
│   └── util/
│       ├── DistanceCalculator.kt         (M4: Haversine)
│       ├── PermissionHelper.kt           (M4: GPS perms)
│       └── NetworkUtils.kt               (M5: connectivity)
└── app/src/main/res/
    ├── values/
    │   └── strings.xml                   (M3: UI strings)
    └── xml/
        └── widget_quick_add.xml          (M6: optional)
```

### 4.2 Mobile Team Integration

#### **CRITICAL: Single Source of Truth Pattern**

```kotlin
/**
 * ALL DATA FLOWS THROUGH M5's LocationRepository!
 * 
 * M3 (UI) → reads from → M5 (Room)
 * M4 (Map) → reads from → M5 (Room)
 * M6 (Servers) → writes to → M5 (Room)
 * 
 * This prevents conflicts and data duplication.
 */

// M5 provides this:
class LocationRepository(
    private val locationDao: LocationDao,
    private val syncQueueDao: SyncQueueDao
) {
    // Read operations (M3, M4 use these)
    fun getAllLocations(): Flow<List<Location>>
    fun getLocationById(id: String): Flow<Location?>
    fun searchLocations(query: String): Flow<List<Location>>
    
    // Write operations (M3, M6 use these)
    suspend fun saveLocation(location: Location)
    suspend fun deleteLocation(id: String)
    
    // Sync operations (M5, M6 use these)
    suspend fun queueForSync(operation: SyncOperation)
    suspend fun processSyncQueue()
}
```

#### **M3 ↔ M5 Interface**

```kotlin
// M3 (UI) uses M5's repository through ViewModel
class LocationViewModel(
    private val repository: LocationRepository // M5 provides this
) : ViewModel() {
    
    val locations = repository.getAllLocations()
        .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
    
    fun createLocation(location: Location) {
        viewModelScope.launch {
            repository.saveLocation(location) // M5 handles storage + sync
        }
    }
}
```

#### **M4 ↔ M5 Interface**

```kotlin
// M4 (Map) uses M5's repository to get locations
class MapViewModel(
    private val repository: LocationRepository // M5 provides this
) : ViewModel() {
    
    val markers = repository.getAllLocations()
        .map { locations ->
            locations.map { it.toMapMarker() }
        }
        .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
}
```

#### **M6 ↔ M5 Interface**

```kotlin
// M6 (Aggregator) fetches from servers, passes to M5 to store
class ServerRepository(
    private val localRepo: LocationRepository, // M5 provides this
    private val apiService: ApiService
) {
    suspend fun syncFromServer(server: Server) {
        try {
            val locations = apiService.getLocations(server.url, server.token)
            
            // Pass to M5 to store (M6 does NOT store directly!)
            locations.forEach { dto ->
                localRepo.saveLocation(dto.toLocation(server.id))
            }
        } catch (e: Exception) {
            // Handle error (don't block other servers)
        }
    }
}
```

#### **M3 ↔ M4 Integration (Map in UI)**

```kotlin
// M3's MapScreen.kt
@Composable
fun MapScreen(
    viewModel: MapViewModel // M4 provides this
) {
    val markers by viewModel.markers.collectAsState()
    val currentPosition by viewModel.currentPosition.collectAsState()
    
    // M4 provides MapView composable
    MapView(
        markers = markers,
        currentPosition = currentPosition,
        onMarkerClick = { location ->
            // M3 handles navigation
            navController.navigate("detail/${location.id}")
        }
    )
}

// M4's MapView.kt
@Composable
fun MapView(
    markers: List<MapMarker>,
    currentPosition: LatLng?,
    onMarkerClick: (Location) -> Unit
) {
    AndroidView(
        factory = { context ->
            // M4's OSM implementation
            MapView(context).apply {
                // Setup map
            }
        },
        update = { mapView ->
            // Update markers
        }
    )
}
```

---

## 5. INTEGRATION & DEPENDENCIES

### 5.1 Dependency Graph

```
Backend:
M1 (API) ─depends on─> M2 (Database)
M1 (API) ─depends on─> M2 (Search Service)
M1 (API) ─depends on─> M2 (Export Service)
M2 (Import) ─depends on─> M1 (Auth to create locations)

Mobile:
M3 (UI) ─depends on─> M5 (Repository)
M3 (UI) ─depends on─> M4 (MapView component)
M4 (Map) ─depends on─> M5 (Repository for locations)
M6 (Aggregator) ─depends on─> M5 (Repository to store data)
M5 (Sync) ─depends on─> M6 (ApiService to call servers)
```

### 5.2 Day 1 Priorities

**Backend (M1 & M2):**
1. M2: Create database entities (Location, Tag, etc.)
2. M2: Create repositories (JPA interfaces)
3. M1: Setup Spring Boot project with security
4. M1: Create LocationService stub (uses M2's repos)
5. M1: Create basic POST /api/locations endpoint
6. Together: Test creating a location end-to-end

**Mobile:**
1. M5: Create Room database with Location entity
2. M5: Create LocationRepository interface
3. M3: Create basic Compose project with navigation
4. M3: Create LocationListScreen (show hardcoded data)
5. M4: Research AndroidView for OSM in Compose
6. M6: Create ApiService interface (Retrofit)
7. Together: Test M3 reading from M5's fake data

### 5.3 Week 1 Integration Milestones

**By End of Week 1:**
- [ ] M1 & M2: Can create location via POST request (Postman)
- [ ] M1 & M2: Can retrieve locations via GET request
- [ ] M3: Can display list of locations in UI (fake data)
- [ ] M5: Can save location to Room and read it back
- [ ] M4: Can display a map with one hardcoded marker
- [ ] M6: Can make HTTP request to backend (any endpoint)

---

## 6. DETAILED MEMBER SPECIFICATIONS

### 6.1 MEMBER 1: Core API + Authentication

#### **Phase 1: Project Setup (Week 1)**

```java
// 1. Create Spring Boot project
// pom.xml dependencies:
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt</artifactId>
        <version>0.9.1</version>
    </dependency>
</dependencies>
```

#### **Phase 2: REST API (Week 1-3)**

**Task 1.1: Location CRUD**

```java
@RestController
@RequestMapping("/api/locations")
public class LocationController {
    
    @Autowired
    private LocationService locationService; // Uses M2's repos
    
    @PostMapping
    public ResponseEntity<Location> create(@RequestBody LocationRequest request) {
        // Validate coordinates
        if (request.getLatitude() < -90 || request.getLatitude() > 90) {
            return ResponseEntity.badRequest().build();
        }
        
        Location location = locationService.create(request);
        return ResponseEntity.status(201).body(location);
    }
    
    @GetMapping
    public ResponseEntity<List<Location>> getAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size
    ) {
        return ResponseEntity.ok(locationService.getAll(page, size));
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<Location> getById(@PathVariable UUID id) {
        return locationService.getById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<Location> update(
        @PathVariable UUID id,
        @RequestBody LocationRequest request
    ) {
        return locationService.update(id, request)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        locationService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

**Task 1.2: LocationService**

```java
@Service
public class LocationService {
    
    @Autowired
    private LocationRepository locationRepository; // M2 provides
    
    @Autowired
    private TagRepository tagRepository; // M2 provides
    
    public Location create(LocationRequest request) {
        Location location = new Location();
        location.setId(UUID.randomUUID());
        location.setLatitude(request.getLatitude());
        location.setLongitude(request.getLongitude());
        location.setTitle(request.getTitle());
        location.setDescription(request.getDescription());
        location.setCreatedAt(Instant.now());
        location.setUpdatedAt(Instant.now());
        
        // Handle tags
        Set<Tag> tags = request.getTags().stream()
            .map(tagName -> tagRepository.findByName(tagName)
                .orElseGet(() -> tagRepository.save(new Tag(tagName))))
            .collect(Collectors.toSet());
        
        location.setTags(tags);
        
        return locationRepository.save(location);
    }
    
    // Other methods...
}
```

#### **Phase 3: Authentication (Week 2-4)**

**Task 1.3: Token Entity & Repository**

```java
@Entity
@Table(name = "tokens")
public class Token {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String tokenValue; // Hashed
    
    @Column(nullable = false)
    private String plainToken; // Store temporarily, only show once
    
    @Enumerated(EnumType.STRING)
    private TokenScope scope; // ALL, COLLECTION, LOCATION
    
    private UUID resourceId; // null for ALL, collection/location ID
    
    @Enumerated(EnumType.STRING)
    private Permission permission; // READ, WRITE
    
    private Instant expiresAt;
    
    private Instant createdAt;
    
    // Getters/setters
}

public interface TokenRepository extends JpaRepository<Token, Long> {
    Optional<Token> findByTokenValue(String hashedToken);
}
```

**Task 1.4: Token Generation**

```java
@Service
public class TokenService {
    
    @Autowired
    private TokenRepository tokenRepository;
    
    private final BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
    
    public TokenResponse generateToken(TokenRequest request) {
        // Generate random token (32 chars)
        String plainToken = generateRandomToken(32);
        
        // Hash it
        String hashedToken = encoder.encode(plainToken);
        
        Token token = new Token();
        token.setTokenValue(hashedToken);
        token.setPlainToken(plainToken); // Store temporarily
        token.setScope(request.getScope());
        token.setResourceId(request.getResourceId());
        token.setPermission(request.getPermission());
        token.setExpiresAt(Instant.now().plus(30, ChronoUnit.DAYS));
        token.setCreatedAt(Instant.now());
        
        tokenRepository.save(token);
        
        // Build URL
        String shareUrl = String.format(
            "%s/api/shared/%s?token=%s",
            serverBaseUrl,
            request.getScope().toString().toLowerCase(),
            plainToken
        );
        
        return new TokenResponse(plainToken, shareUrl);
    }
    
    public boolean validateToken(String plainToken, UUID resourceId, Permission required) {
        // Find all tokens (we need to check each hash)
        List<Token> tokens = tokenRepository.findAll();
        
        for (Token token : tokens) {
            if (encoder.matches(plainToken, token.getTokenValue())) {
                // Check expiration
                if (token.getExpiresAt().isBefore(Instant.now())) {
                    return false;
                }
                
                // Check permission
                if (token.getPermission() != required && 
                    token.getPermission() != Permission.WRITE) {
                    return false; // WRITE includes READ
                }
                
                // Check scope
                if (token.getScope() == TokenScope.ALL) {
                    return true;
                }
                
                if (token.getResourceId().equals(resourceId)) {
                    return true;
                }
                
                return false;
            }
        }
        
        return false;
    }
    
    private String generateRandomToken(int length) {
        String chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
        SecureRandom random = new SecureRandom();
        return random.ints(length, 0, chars.length())
            .mapToObj(chars::charAt)
            .map(Object::toString)
            .collect(Collectors.joining());
    }
}
```

**Task 1.5: Security Filter**

```java
@Component
public class TokenAuthFilter extends OncePerRequestFilter {
    
    @Autowired
    private TokenService tokenService;
    
    @Override
    protected void doFilterInternal(
        HttpServletRequest request,
        HttpServletResponse response,
        FilterChain filterChain
    ) throws ServletException, IOException {
        
        // Get token from header or query param
        String token = request.getHeader("Authorization");
        if (token == null) {
            token = request.getParameter("token");
        }
        
        if (token != null && token.startsWith("Bearer ")) {
            token = token.substring(7);
        }
        
        if (token != null) {
            // Validate (simplified - need to extract resource ID from request)
            boolean valid = tokenService.validateToken(token, null, Permission.READ);
            
            if (valid) {
                // Set authentication
                Authentication auth = new PreAuthenticatedAuthenticationToken(
                    token, null, Collections.emptyList()
                );
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }
        
        filterChain.doFilter(request, response);
    }
}
```

**Task 1.6: Security Configuration**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Autowired
    private TokenAuthFilter tokenAuthFilter;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/tokens/generate").permitAll() // Public
                .requestMatchers("/api/shared/**").permitAll() // Public with token
                .requestMatchers("/h2-console/**").permitAll() // Dev only
                .anyRequest().authenticated()
            )
            .addFilterBefore(tokenAuthFilter, UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}
```

#### **Phase 4: Position Tracking (Week 3-4)**

**Task 1.7: Position Endpoints**

```java
@RestController
@RequestMapping("/api/position")
public class PositionController {
    
    @Autowired
    private PositionService positionService;
    
    @PostMapping
    public ResponseEntity<Position> updatePosition(@RequestBody PositionRequest request) {
        Position position = positionService.updatePosition(
            request.getLatitude(),
            request.getLongitude(),
            request.getTimestamp()
        );
        return ResponseEntity.ok(position);
    }
    
    @GetMapping
    public ResponseEntity<Position> getCurrentPosition() {
        return positionService.getCurrentPosition()
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping("/share")
    public ResponseEntity<TokenResponse> enableSharing() {
        TokenResponse token = positionService.enableSharing();
        return ResponseEntity.ok(token);
    }
}
```

#### **Phase 5: HTTP Caching (Week 4-5)**

**Task 1.8: ETag Support**

```java
@GetMapping("/{id}")
public ResponseEntity<Location> getById(
    @PathVariable UUID id,
    @RequestHeader(value = "If-None-Match", required = false) String ifNoneMatch
) {
    Optional<Location> location = locationService.getById(id);
    
    if (location.isEmpty()) {
        return ResponseEntity.notFound().build();
    }
    
    // Generate ETag from updatedAt timestamp
    String etag = "\"" + location.get().getUpdatedAt().toEpochMilli() + "\"";
    
    // Check if client has current version
    if (etag.equals(ifNoneMatch)) {
        return ResponseEntity.status(304).build(); // Not Modified
    }
    
    return ResponseEntity.ok()
        .eTag(etag)
        .body(location.get());
}
```

#### **Checklist for M1:**

**Week 1:**
- [ ] Spring Boot project created
- [ ] H2 database configured
- [ ] LocationController with POST, GET endpoints
- [ ] LocationService using M2's repositories
- [ ] Can create and retrieve locations via Postman

**Week 2:**
- [ ] All CRUD endpoints working (POST, GET, PUT, DELETE)
- [ ] Pagination for GET /api/locations
- [ ] Token entity created
- [ ] Token generation endpoint working

**Week 3:**
- [ ] Token validation filter working
- [ ] Security configuration complete
- [ ] ACL checking for resources
- [ ] Position tracking endpoints

**Week 4:**
- [ ] ETag caching implemented
- [ ] All endpoints secured with tokens
- [ ] Position sharing with tokens
- [ ] API documentation (Postman collection)

**Week 5:**
- [ ] Integration testing with M2's features
- [ ] Bug fixes
- [ ] Performance optimization

---

### 6.2 MEMBER 2: Database + Export/Import

#### **Phase 1: Database Design (Week 1)**

**Task 2.1: Entity Classes**

```java
// locations table
@Entity
@Table(name = "locations")
public class Location {
    @Id
    private UUID id;
    
    @Column(nullable = false)
    private Double latitude;
    
    @Column(nullable = false)
    private Double longitude;
    
    private String title;
    
    @Column(length = 2000)
    private String description;
    
    private String imageUrl;
    
    @Column(nullable = false)
    private Instant createdAt;
    
    @Column(nullable = false)
    private Instant updatedAt;
    
    @ManyToMany
    @JoinTable(
        name = "location_tags",
        joinColumns = @JoinColumn(name = "location_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();
    
    // Getters/setters
}

// tags table
@Entity
@Table(name = "tags")
public class Tag {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String name;
    
    @ManyToMany(mappedBy = "tags")
    private Set<Location> locations = new HashSet<>();
    
    // Getters/setters
}

// positions table
@Entity
@Table(name = "positions")
public class Position {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String userId; // For future: could link to user
    
    @Column(nullable = false)
    private Double latitude;
    
    @Column(nullable = false)
    private Double longitude;
    
    @Column(nullable = false)
    private Instant timestamp;
    
    private Boolean sharingEnabled = false;
    
    // Getters/setters
}
```

**Task 2.2: Repository Interfaces**

```java
@Repository
public interface LocationRepository extends JpaRepository<Location, UUID> {
    
    // M1 needs these for basic CRUD
    Optional<Location> findById(UUID id);
    List<Location> findAll(Pageable pageable);
    
    // M2 provides these for search
    @Query("SELECT l FROM Location l WHERE " +
           "LOWER(l.title) LIKE LOWER(CONCAT('%', :keyword, '%')) OR " +
           "LOWER(l.description) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    List<Location> searchByKeyword(@Param("keyword") String keyword);
    
    @Query("SELECT l FROM Location l JOIN l.tags t WHERE t.name IN :tagNames")
    List<Location> findByTagsIn(@Param("tagNames") List<String> tagNames);
    
    // For proximity search (implemented in custom repo)
    List<Location> findWithinDistance(Double latitude, Double longitude, Double radiusKm);
}

@Repository
public interface TagRepository extends JpaRepository<Tag, Long> {
    Optional<Tag> findByName(String name);
    
    @Query("SELECT DISTINCT t FROM Tag t ORDER BY t.name")
    List<Tag> findAllDistinct();
}
```

**Task 2.3: Custom Repository for Proximity**

```java
@Repository
public class LocationRepositoryCustomImpl {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    public List<Location> findWithinDistance(
        Double lat, Double lon, Double radiusKm
    ) {
        // Use Haversine formula in SQL
        String sql = """
            SELECT l.* FROM locations l
            WHERE (
                6371 * acos(
                    cos(radians(:lat)) * cos(radians(l.latitude)) *
                    cos(radians(l.longitude) - radians(:lon)) +
                    sin(radians(:lat)) * sin(radians(l.latitude))
                )
            ) <= :radius
            ORDER BY (
                6371 * acos(
                    cos(radians(:lat)) * cos(radians(l.latitude)) *
                    cos(radians(l.longitude) - radians(:lon)) +
                    sin(radians(:lat)) * sin(radians(l.latitude))
                )
            )
            """;
        
        Query query = entityManager.createNativeQuery(sql, Location.class);
        query.setParameter("lat", lat);
        query.setParameter("lon", lon);
        query.setParameter("radius", radiusKm);
        
        return query.getResultList();
    }
}
```

#### **Phase 2: Search Functionality (Week 2-3)**

**Task 2.4: Search Service**

```java
@Service
public class SearchService {
    
    @Autowired
    private LocationRepository locationRepository;
    
    public List<Location> searchByKeyword(String keyword) {
        if (keyword == null || keyword.isBlank()) {
            return Collections.emptyList();
        }
        return locationRepository.searchByKeyword(keyword);
    }
    
    public List<Location> searchByTags(List<String> tags) {
        if (tags == null || tags.isEmpty()) {
            return Collections.emptyList();
        }
        return locationRepository.findByTagsIn(tags);
    }
    
    public List<Location> searchByProximity(
        Double latitude, Double longitude, Double radiusKm
    ) {
        validateCoordinates(latitude, longitude);
        if (radiusKm <= 0) {
            throw new IllegalArgumentException("Radius must be positive");
        }
        
        return locationRepository.findWithinDistance(latitude, longitude, radiusKm);
    }
    
    public List<Location> searchCombined(SearchRequest request) {
        List<Location> results = new ArrayList<>();
        
        // Start with all locations
        results.addAll(locationRepository.findAll());
        
        // Filter by keyword
        if (request.getKeyword() != null) {
            List<Location> keywordResults = searchByKeyword(request.getKeyword());
            results.retainAll(keywordResults);
        }
        
        // Filter by tags
        if (request.getTags() != null && !request.getTags().isEmpty()) {
            List<Location> tagResults = searchByTags(request.getTags());
            results.retainAll(tagResults);
        }
        
        // Filter by proximity
        if (request.getLatitude() != null && request.getLongitude() != null) {
            Double radius = request.getRadiusKm() != null ? request.getRadiusKm() : 10.0;
            List<Location> proximityResults = 
                searchByProximity(request.getLatitude(), request.getLongitude(), radius);
            results.retainAll(proximityResults);
        }
        
        return results;
    }
    
    private void validateCoordinates(Double lat, Double lon) {
        if (lat < -90 || lat > 90) {
            throw new IllegalArgumentException("Latitude must be between -90 and 90");
        }
        if (lon < -180 || lon > 180) {
            throw new IllegalArgumentException("Longitude must be between -180 and 180");
        }
    }
}
```

**Task 2.5: Search Controller (M1 exposes, M2 implements logic)**

```java
// M1 creates this controller, calls M2's service
@RestController
@RequestMapping("/api/search")
public class SearchController {
    
    @Autowired
    private SearchService searchService; // M2's service
    
    @GetMapping
    public ResponseEntity<List<Location>> search(
        @RequestParam(required = false) String keyword,
        @RequestParam(required = false) List<String> tags,
        @RequestParam(required = false) Double latitude,
        @RequestParam(required = false) Double longitude,
        @RequestParam(required = false, defaultValue = "10") Double radius
    ) {
        SearchRequest request = new SearchRequest();
        request.setKeyword(keyword);
        request.setTags(tags);
        request.setLatitude(latitude);
        request.setLongitude(longitude);
        request.setRadiusKm(radius);
        
        List<Location> results = searchService.searchCombined(request);
        return ResponseEntity.ok(results);
    }
}
```

#### **Phase 3: Collections (Week 2-3)**

**Task 2.6: Collection Service**

```java
@Service
public class CollectionService {
    
    @Autowired
    private TagRepository tagRepository;
    
    @Autowired
    private LocationRepository locationRepository;
    
    public List<Collection> getAllCollections() {
        List<Collection> collections = new ArrayList<>();
        
        // "All" collection
        long totalCount = locationRepository.count();
        collections.add(new Collection("all", "All Locations", totalCount));
        
        // Tag-based collections
        List<Tag> tags = tagRepository.findAllDistinct();
        for (Tag tag : tags) {
            long count = locationRepository.countByTagsContaining(tag);
            collections.add(new Collection(tag.getName(), tag.getName(), count));
        }
        
        return collections;
    }
    
    public List<Location> getCollectionLocations(String collectionId) {
        if ("all".equals(collectionId)) {
            return locationRepository.findAll();
        }
        
        // Find tag
        Optional<Tag> tag = tagRepository.findByName(collectionId);
        if (tag.isEmpty()) {
            return Collections.emptyList();
        }
        
        return locationRepository.findByTagsContaining(tag.get());
    }
}

// DTO for collection info
public class Collection {
    private String id;
    private String name;
    private Long count;
    
    // Constructor, getters/setters
}
```

#### **Phase 4: Export (Week 3-5)**

**Task 2.7: GPX Export**

```java
@Service
public class ExportService {
    
    public String exportToGPX(List<Location> locations) {
        StringBuilder gpx = new StringBuilder();
        
        gpx.append("<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n");
        gpx.append("<gpx version=\"1.1\" creator=\"LocationManager\" ");
        gpx.append("xmlns=\"http://www.topografix.com/GPX/1/1\">\n");
        
        for (Location location : locations) {
            gpx.append(String.format(
                "  <wpt lat=\"%f\" lon=\"%f\">\n",
                location.getLatitude(),
                location.getLongitude()
            ));
            
            if (location.getTitle() != null) {
                gpx.append(String.format("    <name>%s</name>\n", 
                    escapeXml(location.getTitle())));
            }
            
            if (location.getDescription() != null) {
                gpx.append(String.format("    <desc>%s</desc>\n", 
                    escapeXml(location.getDescription())));
            }
            
            // Add tags as keywords
            if (!location.getTags().isEmpty()) {
                String tags = location.getTags().stream()
                    .map(Tag::getName)
                    .collect(Collectors.joining(","));
                gpx.append(String.format("    <keywords>%s</keywords>\n", tags));
            }
            
            gpx.append("  </wpt>\n");
        }
        
        gpx.append("</gpx>");
        
        return gpx.toString();
    }
    
    private String escapeXml(String text) {
        return text.replace("&", "&amp;")
                   .replace("<", "&lt;")
                   .replace(">", "&gt;")
                   .replace("\"", "&quot;")
                   .replace("'", "&apos;");
    }
}
```

**Task 2.8: KML Export**

```java
public String exportToKML(List<Location> locations) {
    StringBuilder kml = new StringBuilder();
    
    kml.append("<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n");
    kml.append("<kml xmlns=\"http://www.opengis.net/kml/2.2\">\n");
    kml.append("  <Document>\n");
    kml.append("    <name>My Locations</name>\n");
    
    for (Location location : locations) {
        kml.append("    <Placemark>\n");
        
        if (location.getTitle() != null) {
            kml.append(String.format("      <name>%s</name>\n", 
                escapeXml(location.getTitle())));
        }
        
        if (location.getDescription() != null) {
            kml.append(String.format("      <description>%s</description>\n", 
                escapeXml(location.getDescription())));
        }
        
        kml.append("      <Point>\n");
        kml.append(String.format("        <coordinates>%f,%f,0</coordinates>\n",
            location.getLongitude(), location.getLatitude())); // Note: lon,lat in KML
        kml.append("      </Point>\n");
        kml.append("    </Placemark>\n");
    }
    
    kml.append("  </Document>\n");
    kml.append("</kml>");
    
    return kml.toString();
}
```

**Task 2.9: GeoJSON Export**

```java
public String exportToGeoJSON(List<Location> locations) {
    JSONObject root = new JSONObject();
    root.put("type", "FeatureCollection");
    
    JSONArray features = new JSONArray();
    
    for (Location location : locations) {
        JSONObject feature = new JSONObject();
        feature.put("type", "Feature");
        
        // Geometry
        JSONObject geometry = new JSONObject();
        geometry.put("type", "Point");
        geometry.put("coordinates", new JSONArray()
            .put(location.getLongitude())
            .put(location.getLatitude()));
        feature.put("geometry", geometry);
        
        // Properties
        JSONObject properties = new JSONObject();
        properties.put("title", location.getTitle());
        properties.put("description", location.getDescription());
        
        JSONArray tags = new JSONArray();
        location.getTags().forEach(tag -> tags.put(tag.getName()));
        properties.put("tags", tags);
        
        feature.put("properties", properties);
        
        features.put(feature);
    }
    
    root.put("features", features);
    
    return root.toString(2); // Pretty print with indent
}
```

**Task 2.10: Export Controller**

```java
@RestController
@RequestMapping("/api/export")
public class ExportController {
    
    @Autowired
    private ExportService exportService;
    
    @Autowired
    private CollectionService collectionService;
    
    @GetMapping("/{collectionId}")
    public ResponseEntity<String> exportCollection(
        @PathVariable String collectionId,
        @RequestParam(defaultValue = "gpx") String format
    ) {
        List<Location> locations = collectionService.getCollectionLocations(collectionId);
        
        String content;
        String contentType;
        String filename;
        
        switch (format.toLowerCase()) {
            case "kml":
                content = exportService.exportToKML(locations);
                contentType = "application/vnd.google-earth.kml+xml";
                filename = collectionId + ".kml";
                break;
            case "geojson":
                content = exportService.exportToGeoJSON(locations);
                contentType = "application/geo+json";
                filename = collectionId + ".geojson";
                break;
            case "gpx":
            default:
                content = exportService.exportToGPX(locations);
                contentType = "application/gpx+xml";
                filename = collectionId + ".gpx";
                break;
        }
        
        return ResponseEntity.ok()
            .header("Content-Disposition", "attachment; filename=" + filename)
            .contentType(MediaType.parseMediaType(contentType))
            .body(content);
    }
}
```

#### **Phase 5: Import (Week 4-6)**

**Task 2.11: GPX Parser**

```java
@Service
public class ImportService {
    
    @Autowired
    private LocationService locationService;
    
    public List<Location> importFromGPX(String gpxContent) throws Exception {
        List<Location> locations = new ArrayList<>();
        
        DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
        DocumentBuilder builder = factory.newDocumentBuilder();
        
        Document doc = builder.parse(
            new InputSource(new StringReader(gpxContent))
        );
        
        NodeList waypoints = doc.getElementsByTagName("wpt");
        
        for (int i = 0; i < waypoints.getLength(); i++) {
            Element wpt = (Element) waypoints.item(i);
            
            Double lat = Double.parseDouble(wpt.getAttribute("lat"));
            Double lon = Double.parseDouble(wpt.getAttribute("lon"));
            
            String title = getElementText(wpt, "name");
            String description = getElementText(wpt, "desc");
            String keywords = getElementText(wpt, "keywords");
            
            LocationRequest request = new LocationRequest();
            request.setLatitude(lat);
            request.setLongitude(lon);
            request.setTitle(title);
            request.setDescription(description);
            
            // Parse tags from keywords
            if (keywords != null) {
                List<String> tags = Arrays.asList(keywords.split(","));
                request.setTags(tags);
            }
            
            // Add import tag
            request.getTags().add("imported-" + LocalDate.now());
            
            Location location = locationService.create(request);
            locations.add(location);
        }
        
        return locations;
    }
    
    private String getElementText(Element parent, String tagName) {
        NodeList nodes = parent.getElementsByTagName(tagName);
        if (nodes.getLength() > 0) {
            return nodes.item(0).getTextContent();
        }
        return null;
    }
}
```

**Task 2.12: KML & GeoJSON Parsers** (similar structure)

**Task 2.13: Import Controller**

```java
@RestController
@RequestMapping("/api/import")
public class ImportController {
    
    @Autowired
    private ImportService importService;
    
    @PostMapping
    public ResponseEntity<ImportResponse> importFile(
        @RequestParam("file") MultipartFile file,
        @RequestParam(required = false) String format
    ) {
        try {
            String content = new String(file.getBytes(), StandardCharsets.UTF_8);
            
            // Auto-detect format if not specified
            if (format == null) {
                format = detectFormat(content, file.getOriginalFilename());
            }
            
            List<Location> locations;
            
            switch (format.toLowerCase()) {
                case "kml":
                    locations = importService.importFromKML(content);
                    break;
                case "geojson":
                    locations = importService.importFromGeoJSON(content);
                    break;
                case "gpx":
                default:
                    locations = importService.importFromGPX(content);
                    break;
            }
            
            ImportResponse response = new ImportResponse();
            response.setSuccess(true);
            response.setCount(locations.size());
            response.setLocations(locations);
            
            return ResponseEntity.ok(response);
            
        } catch (Exception e) {
            ImportResponse response = new ImportResponse();
            response.setSuccess(false);
            response.setError(e.getMessage());
            return ResponseEntity.badRequest().body(response);
        }
    }
    
    private String detectFormat(String content, String filename) {
        if (content.contains("<gpx")) return "gpx";
        if (content.contains("<kml")) return "kml";
        if (content.contains("\"type\":\"FeatureCollection\"")) return "geojson";
        
        // Fallback to filename extension
        if (filename.endsWith(".kml")) return "kml";
        if (filename.endsWith(".geojson") || filename.endsWith(".json")) return "geojson";
        
        return "gpx"; // Default
    }
}
```

#### **Checklist for M2:**

**Week 1:**
- [ ] All entity classes created (Location, Tag, Position, etc.)
- [ ] All JPA repositories created
- [ ] Basic queries working (findAll, findById)
- [ ] Can insert and read locations from database

**Week 2:**
- [ ] Search by keyword working
- [ ] Search by tags working
- [ ] Proximity search with Haversine distance working
- [ ] Collection service implemented

**Week 3:**
- [ ] Combined search (keyword + tags + proximity)
- [ ] Collection listing working
- [ ] GPX export implemented
- [ ] KML export implemented

**Week 4:**
- [ ] GeoJSON export implemented
- [ ] GPX import working
- [ ] KML import working
- [ ] GeoJSON import working

**Week 5:**
- [ ] Query optimization (indexes, caching)
- [ ] Integration testing with M1's API
- [ ] File format validation
- [ ] Error handling for malformed files

---

### 6.3 MEMBER 3: UI Lead - All Screens

#### **Phase 1: Project Setup (Week 1)**

**Task 3.1: Create Android Project**

```kotlin
// build.gradle.kts (Project level)
plugins {
    id("com.android.application") version "8.2.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.20" apply false
}

// build.gradle.kts (App level)
android {
    namespace = "com.locationmanager"
    compileSdk = 34
    
    defaultConfig {
        minSdk = 26
        targetSdk = 34
    }
    
    buildFeatures {
        compose = true
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.4"
    }
}

dependencies {
    // Compose
    val composeBom = platform("androidx.compose:compose-bom:2023.10.01")
    implementation(composeBom)
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.activity:activity-compose:1.8.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.6.2")
    implementation("androidx.navigation:navigation-compose:2.7.5")
    
    // Room (M5 will add)
    // Retrofit (M6 will add)
    // OSM (M4 will add)
}
```

#### **Phase 2: Authentication UI (Week 1-2)**

**Task 3.2: Token Storage (SharedPreferences)**

```kotlin
// M3 creates this to store tokens per server
class TokenManager(private val context: Context) {
    
    private val prefs = context.getSharedPreferences("auth_tokens", Context.MODE_PRIVATE)
    
    // Store token for a server
    fun saveToken(serverUrl: String, token: String) {
        prefs.edit().putString(serverUrl, token).apply()
    }
    
    // Get token for a server
    fun getToken(serverUrl: String): String? {
        return prefs.getString(serverUrl, null)
    }
    
    // Remove token for a server
    fun removeToken(serverUrl: String) {
        prefs.edit().remove(serverUrl).apply()
    }
    
    // Get all servers with tokens
    fun getAllServerTokens(): Map<String, String> {
        return prefs.all.mapValues { it.value as String }
    }
    
    // Clear all tokens
    fun clearAll() {
        prefs.edit().clear().apply()
    }
}
```

**Task 3.3: Server Management Screen**

```kotlin
// M3 creates the UI, M6 will use this data for API calls
@Composable
fun ServerManagementScreen(
    viewModel: ServerViewModel, // M6 provides ViewModel
    navController: NavController
) {
    val servers by viewModel.servers.collectAsState()
    
    Scaffold(
        topBar = {
            TopAppBar(title = { Text("Manage Servers") })
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = { navController.navigate("add_server") }
            ) {
                Icon(Icons.Default.Add, "Add Server")
            }
        }
    ) { padding ->
        LazyColumn(modifier = Modifier.padding(padding)) {
            items(servers) { server ->
                ServerCard(
                    server = server,
                    onEdit = { navController.navigate("edit_server/${server.id}") },
                    onDelete = { viewModel.deleteServer(server.id) },
                    onTest = { viewModel.testConnection(server.id) }
                )
            }
        }
    }
}

@Composable
fun ServerCard(
    server: Server,
    onEdit: () -> Unit,
    onDelete: () -> Unit,
    onTest: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(8.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Column {
                    Text(
                        text = server.name,
                        style = MaterialTheme.typography.titleMedium
                    )
                    Text(
                        text = server.url,
                        style = MaterialTheme.typography.bodySmall,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
                
                // Status indicator
                StatusIndicator(status = server.status)
            }
            
            Spacer(modifier = Modifier.height(8.dp))
            
            Row(
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                TextButton(onClick = onTest) {
                    Text("Test Connection")
                }
                TextButton(onClick = onEdit) {
                    Text("Edit")
                }
                TextButton(
                    onClick = onDelete,
                    colors = ButtonDefaults.textButtonColors(
                        contentColor = MaterialTheme.colorScheme.error
                    )
                ) {
                    Text("Delete")
                }
            }
        }
    }
}

@Composable
fun StatusIndicator(status: ServerStatus) {
    val color = when (status) {
        ServerStatus.CONNECTED -> Color.Green
        ServerStatus.DISCONNECTED -> Color.Gray
        ServerStatus.UNAUTHORIZED -> Color.Red
        ServerStatus.ERROR -> Color.Orange
    }
    
    Row(verticalAlignment = Alignment.CenterVertically) {
        Box(
            modifier = Modifier
                .size(12.dp)
                .background(color, shape = CircleShape)
        )
        Spacer(modifier = Modifier.width(4.dp))
        Text(
            text = status.name,
            style = MaterialTheme.typography.bodySmall
        )
    }
}

enum class ServerStatus {
    CONNECTED,
    DISCONNECTED,
    UNAUTHORIZED,
    ERROR
}
```

**Task 3.4: Add/Edit Server Screen**

```kotlin
@Composable
fun AddServerScreen(
    viewModel: ServerViewModel,
    navController: NavController
) {
    var serverName by remember { mutableStateOf("") }
    var serverUrl by remember { mutableStateOf("") }
    var serverToken by remember { mutableStateOf("") }
    var showToken by remember { mutableStateOf(false) }
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Add Server") },
                navigationIcon = {
                    IconButton(onClick = { navController.popBackStack() }) {
                        Icon(Icons.Default.ArrowBack, "Back")
                    }
                }
            )
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .padding(16.dp)
                .fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            // Server Name
            OutlinedTextField(
                value = serverName,
                onValueChange = { serverName = it },
                label = { Text("Server Name") },
                placeholder = { Text("My Location Server") },
                modifier = Modifier.fillMaxWidth()
            )
            
            // Server URL
            OutlinedTextField(
                value = serverUrl,
                onValueChange = { serverUrl = it },
                label = { Text("Server URL") },
                placeholder = { Text("https://example.com") },
                modifier = Modifier.fillMaxWidth(),
                keyboardOptions = KeyboardOptions(
                    keyboardType = KeyboardType.Uri
                )
            )
            
            // Token (optional)
            OutlinedTextField(
                value = serverToken,
                onValueChange = { serverToken = it },
                label = { Text("Access Token (optional)") },
                placeholder = { Text("Paste your token here") },
                modifier = Modifier.fillMaxWidth(),
                visualTransformation = if (showToken) {
                    VisualTransformation.None
                } else {
                    PasswordVisualTransformation()
                },
                trailingIcon = {
                    IconButton(onClick = { showToken = !showToken }) {
                        Icon(
                            if (showToken) Icons.Default.Visibility 
                            else Icons.Default.VisibilityOff,
                            "Toggle visibility"
                        )
                    }
                }
            )
            
            Text(
                text = "💡 If the server requires authentication, you'll need a token. " +
                       "Ask the server owner to generate one for you.",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            
            Spacer(modifier = Modifier.weight(1f))
            
            // Save Button
            Button(
                onClick = {
                    viewModel.addServer(
                        name = serverName,
                        url = serverUrl,
                        token = serverToken.ifEmpty { null }
                    )
                    navController.popBackStack()
                },
                modifier = Modifier.fillMaxWidth(),
                enabled = serverName.isNotBlank() && serverUrl.isNotBlank()
            ) {
                Text("Add Server")
            }
        }
    }
}
```

**Task 3.5: Token Display Screen (for received tokens)**

```kotlin
@Composable
fun TokenDisplayScreen(
    token: String,
    shareUrl: String,
    navController: NavController
) {
    val context = LocalContext.current
    val clipboardManager = LocalClipboardManager.current
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Share Token") },
                navigationIcon = {
                    IconButton(onClick = { navController.popBackStack() }) {
                        Icon(Icons.Default.Close, "Close")
                    }
                }
            )
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .padding(16.dp)
                .fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            Text(
                text = "Token Generated Successfully! ✅",
                style = MaterialTheme.typography.headlineSmall,
                color = MaterialTheme.colorScheme.primary
            )
            
            Text(
                text = "Share this token with someone to give them access to your locations. " +
                       "This token will only be shown once!",
                style = MaterialTheme.typography.bodyMedium
            )
            
            // Token display
            Card(
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                )
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text(
                        text = "Access Token:",
                        style = MaterialTheme.typography.labelMedium
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Text(
                        text = token,
                        style = MaterialTheme.typography.bodyLarge.copy(
                            fontFamily = FontFamily.Monospace
                        )
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Row(
                        horizontalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        Button(
                            onClick = {
                                clipboardManager.setText(AnnotatedString(token))
                                Toast.makeText(context, "Token copied!", Toast.LENGTH_SHORT).show()
                            }
                        ) {
                            Icon(Icons.Default.ContentCopy, null)
                            Spacer(modifier = Modifier.width(4.dp))
                            Text("Copy Token")
                        }
                    }
                }
            }
            
            // Full URL display
            Card(
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                )
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text(
                        text = "Complete URL (with token):",
                        style = MaterialTheme.typography.labelMedium
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Text(
                        text = shareUrl,
                        style = MaterialTheme.typography.bodySmall.copy(
                            fontFamily = FontFamily.Monospace
                        )
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Button(
                        onClick = {
                            val shareIntent = Intent().apply {
                                action = Intent.ACTION_SEND
                                putExtra(Intent.EXTRA_TEXT, shareUrl)
                                type = "text/plain"
                            }
                            context.startActivity(Intent.createChooser(shareIntent, "Share via"))
                        }
                    ) {
                        Icon(Icons.Default.Share, null)
                        Spacer(modifier = Modifier.width(4.dp))
                        Text("Share URL")
                    }
                }
            }
            
            Text(
                text = "⚠️ Warning: Anyone with this token can access your locations. " +
                       "Keep it secure!",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.error
            )
        }
    }
}
```

#### **Checklist for M3:**

**Week 1:**
- [ ] Android project setup with Compose
- [ ] Navigation graph created
- [ ] Material 3 theme configured
- [ ] TokenManager class created
- [ ] Server management screen UI
- [ ] Add server screen UI

**Week 2:**
- [ ] Location list screen
- [ ] Location detail screen
- [ ] Create/edit location form
- [ ] Token display screen

**Week 3:**
- [ ] Search screen with filters
- [ ] Settings screen
- [ ] Loading/error states
- [ ] Empty states

**Week 4:**
- [ ] Polish UI/UX
- [ ] Add animations
- [ ] Test all navigation flows
- [ ] Integration with M4's map

**Week 5:**
- [ ] Integration with M5's data layer
- [ ] Bug fixes
- [ ] UI testing
- [ ] Prepare demo

---

### 6.4 MEMBER 4: Map & GPS

*(Continuing from existing structure...)*

---

### 6.5 MEMBER 5: Local Data & Offline Sync

*(Continuing from existing structure...)*

---

### 6.6 MEMBER 6: Aggregator & Authentication

#### **CRITICAL ROLE: M6 handles ALL network communication and token authentication**

**Architecture Principle:**
- M3 provides the UI for token input
- M3 stores tokens in SharedPreferences
- **M6 READS tokens from SharedPreferences and adds them to API requests**
- M6 handles authentication errors (401/403)

#### **Phase 1: API Client Setup (Week 1)**

**Task 6.1: Retrofit Setup with Authentication**

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.11.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

**Task 6.2: Authentication Interceptor**

```kotlin
// M6 creates this - CRITICAL for authentication
class AuthInterceptor(
    private val tokenManager: TokenManager // M3's class
) : Interceptor {
    
    override fun intercept(chain: Interceptor.Chain): Response {
        val originalRequest = chain.request()
        
        // Extract server URL from request
        val serverUrl = "${originalRequest.url.scheme}://${originalRequest.url.host}"
        
        // Get token for this server
        val token = tokenManager.getToken(serverUrl)
        
        // If token exists, add it to the request
        val newRequest = if (token != null) {
            originalRequest.newBuilder()
                .header("Authorization", "Bearer $token")
                .build()
        } else {
            originalRequest
        }
        
        return chain.proceed(newRequest)
    }
}
```

**Task 6.3: API Service Interface**

```kotlin
interface LocationApiService {
    
    @GET("api/locations")
    suspend fun getLocations(
        @Query("page") page: Int = 0,
        @Query("size") size: Int = 100
    ): List<LocationDto>
    
    @GET("api/locations/{id}")
    suspend fun getLocation(@Path("id") id: String): LocationDto
    
    @POST("api/locations")
    suspend fun createLocation(@Body location: LocationDto): LocationDto
    
    @PUT("api/locations/{id}")
    suspend fun updateLocation(
        @Path("id") id: String,
        @Body location: LocationDto
    ): LocationDto
    
    @DELETE("api/locations/{id}")
    suspend fun deleteLocation(@Path("id") id: String)
    
    @GET("api/search")
    suspend fun searchLocations(
        @Query("keyword") keyword: String?,
        @Query("tags") tags: List<String>?,
        @Query("latitude") latitude: Double?,
        @Query("longitude") longitude: Double?,
        @Query("radius") radius: Double?
    ): List<LocationDto>
    
    @GET("api/collections")
    suspend fun getCollections(): List<CollectionDto>
    
    @GET("api/collections/{id}")
    suspend fun getCollectionLocations(@Path("id") id: String): List<LocationDto>
    
    // Token generation (for sharing)
    @POST("api/tokens/generate")
    suspend fun generateToken(@Body request: TokenRequestDto): TokenResponseDto
    
    // Position tracking
    @POST("api/position")
    suspend fun updatePosition(@Body position: PositionDto)
    
    @GET("api/position")
    suspend fun getCurrentPosition(): PositionDto
}
```

**Task 6.4: Retrofit Client Builder**

```kotlin
class ApiClientFactory(
    private val tokenManager: TokenManager
) {
    
    fun createClient(baseUrl: String): LocationApiService {
        val authInterceptor = AuthInterceptor(tokenManager)
        
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = HttpLoggingInterceptor.Level.BODY
        }
        
        val okHttpClient = OkHttpClient.Builder()
            .addInterceptor(authInterceptor) // CRITICAL: Adds token to requests
            .addInterceptor(loggingInterceptor)
            .connectTimeout(10, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .build()
        
        val retrofit = Retrofit.Builder()
            .baseUrl(baseUrl)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
        
        return retrofit.create(LocationApiService::class.java)
    }
}
```

#### **Phase 2: Multi-Server Management (Week 2-3)**

**Task 6.5: Server Entity & DAO**

```kotlin
@Entity(tableName = "servers")
data class ServerEntity(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val name: String,
    val url: String,
    val isActive: Boolean = true,
    val lastSyncTime: Long? = null,
    val status: String = "DISCONNECTED" // CONNECTED, DISCONNECTED, UNAUTHORIZED, ERROR
)

@Dao
interface ServerDao {
    @Query("SELECT * FROM servers WHERE isActive = 1")
    fun getActiveServers(): Flow<List<ServerEntity>>
    
    @Query("SELECT * FROM servers WHERE id = :id")
    suspend fun getServerById(id: Long): ServerEntity?
    
    @Insert
    suspend fun insertServer(server: ServerEntity): Long
    
    @Update
    suspend fun updateServer(server: ServerEntity)
    
    @Delete
    suspend fun deleteServer(server: ServerEntity)
    
    @Query("UPDATE servers SET status = :status WHERE id = :serverId")
    suspend fun updateServerStatus(serverId: Long, status: String)
    
    @Query("UPDATE servers SET lastSyncTime = :time WHERE id = :serverId")
    suspend fun updateLastSyncTime(serverId: Long, time: Long)
}
```

**Task 6.6: Server Repository**

```kotlin
class ServerRepository(
    private val serverDao: ServerDao,
    private val tokenManager: TokenManager,
    private val apiClientFactory: ApiClientFactory,
    private val locationRepository: LocationRepository // M5 provides
) {
    
    val servers: Flow<List<Server>> = serverDao.getActiveServers()
        .map { entities -> entities.map { it.toServer() } }
    
    suspend fun addServer(name: String, url: String, token: String?) {
        // Normalize URL
        val normalizedUrl = url.trim().let {
            if (!it.startsWith("http")) "https://$it" else it
        }.trimEnd('/')
        
        // Save token if provided
        if (token != null && token.isNotBlank()) {
            tokenManager.saveToken(normalizedUrl, token)
        }
        
        // Save server
        val server = ServerEntity(
            name = name,
            url = normalizedUrl,
            isActive = true
        )
        
        serverDao.insertServer(server)
    }
    
    suspend fun updateServer(id: Long, name: String, url: String, token: String?) {
        val server = serverDao.getServerById(id) ?: return
        
        val normalizedUrl = url.trim().let {
            if (!it.startsWith("http")) "https://$it" else it
        }.trimEnd('/')
        
        // Update token
        if (token != null && token.isNotBlank()) {
            tokenManager.saveToken(normalizedUrl, token)
        } else {
            tokenManager.removeToken(server.url) // Remove old URL token
        }
        
        serverDao.updateServer(
            server.copy(name = name, url = normalizedUrl)
        )
    }
    
    suspend fun deleteServer(id: Long) {
        val server = serverDao.getServerById(id) ?: return
        tokenManager.removeToken(server.url)
        serverDao.deleteServer(server)
    }
    
    suspend fun testConnection(serverId: Long): Boolean {
        val server = serverDao.getServerById(serverId) ?: return false
        
        return try {
            val apiService = apiClientFactory.createClient(server.url)
            
            // Try to fetch locations (or use a health check endpoint)
            apiService.getLocations(page = 0, size = 1)
            
            // Update status to CONNECTED
            serverDao.updateServerStatus(serverId, "CONNECTED")
            true
            
        } catch (e: retrofit2.HttpException) {
            when (e.code()) {
                401, 403 -> {
                    // Unauthorized - invalid or missing token
                    serverDao.updateServerStatus(serverId, "UNAUTHORIZED")
                }
                else -> {
                    serverDao.updateServerStatus(serverId, "ERROR")
                }
            }
            false
        } catch (e: Exception) {
            // Network error
            serverDao.updateServerStatus(serverId, "DISCONNECTED")
            false
        }
    }
}
```

#### **Phase 3: Multi-Server Aggregation (Week 3-5)**

**Task 6.7: Parallel Fetching with Authentication**

```kotlin
class MultiServerSyncUseCase(
    private val serverRepository: ServerRepository,
    private val locationRepository: LocationRepository, // M5 provides
    private val apiClientFactory: ApiClientFactory,
    private val serverDao: ServerDao
) {
    
    suspend fun syncAllServers(): SyncResult {
        val servers = serverDao.getActiveServers().first()
        
        if (servers.isEmpty()) {
            return SyncResult(
                success = true,
                message = "No servers configured",
                locationsCount = 0
            )
        }
        
        // Fetch from all servers in parallel
        val results = supervisorScope {
            servers.map { server ->
                async {
                    fetchFromServer(server)
                }
            }.awaitAll()
        }
        
        // Combine results
        val allLocations = results.flatMap { it.locations }
        val errors = results.filter { !it.success }
        
        // Save to local database (M5)
        locationRepository.saveLocationsFromServers(allLocations)
        
        return SyncResult(
            success = errors.isEmpty(),
            message = if (errors.isEmpty()) {
                "Synced ${allLocations.size} locations from ${servers.size} servers"
            } else {
                "Synced with errors: ${errors.map { it.error }.joinToString()}"
            },
            locationsCount = allLocations.size
        )
    }
    
    private suspend fun fetchFromServer(server: ServerEntity): ServerSyncResult {
        return try {
            // Create API client for this server (with token from TokenManager)
            val apiService = apiClientFactory.createClient(server.url)
            
            // Set timeout for this server
            withTimeout(10000) { // 10 seconds
                val locations = apiService.getLocations()
                
                // Tag locations with source server
                val taggedLocations = locations.map { dto ->
                    dto.toLocation().copy(
                        sourceServerId = server.id,
                        sourceServerName = server.name
                    )
                }
                
                // Update server status
                serverDao.updateServerStatus(server.id, "CONNECTED")
                serverDao.updateLastSyncTime(server.id, System.currentTimeMillis())
                
                ServerSyncResult(
                    success = true,
                    locations = taggedLocations,
                    serverId = server.id
                )
            }
            
        } catch (e: retrofit2.HttpException) {
            when (e.code()) {
                401, 403 -> {
                    // Authentication failed
                    serverDao.updateServerStatus(server.id, "UNAUTHORIZED")
                    ServerSyncResult(
                        success = false,
                        error = "Authentication failed for ${server.name}. Check your token.",
                        serverId = server.id
                    )
                }
                else -> {
                    serverDao.updateServerStatus(server.id, "ERROR")
                    ServerSyncResult(
                        success = false,
                        error = "HTTP ${e.code()} from ${server.name}",
                        serverId = server.id
                    )
                }
            }
        } catch (e: TimeoutCancellationException) {
            serverDao.updateServerStatus(server.id, "DISCONNECTED")
            ServerSyncResult(
                success = false,
                error = "Timeout connecting to ${server.name}",
                serverId = server.id
            )
        } catch (e: Exception) {
            serverDao.updateServerStatus(server.id, "DISCONNECTED")
            ServerSyncResult(
                success = false,
                error = "Failed to connect to ${server.name}: ${e.message}",
                serverId = server.id
            )
        }
    }
}

data class ServerSyncResult(
    val success: Boolean,
    val locations: List<Location> = emptyList(),
    val error: String? = null,
    val serverId: Long
)

data class SyncResult(
    val success: Boolean,
    val message: String,
    val locationsCount: Int
)
```

**Task 6.8: ViewModel for Server Management**

```kotlin
class ServerViewModel(
    private val serverRepository: ServerRepository,
    private val multiServerSyncUseCase: MultiServerSyncUseCase
) : ViewModel() {
    
    val servers: StateFlow<List<Server>> = serverRepository.servers
        .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
    
    private val _syncStatus = MutableStateFlow<SyncStatus>(SyncStatus.Idle)
    val syncStatus: StateFlow<SyncStatus> = _syncStatus.asStateFlow()
    
    fun addServer(name: String, url: String, token: String?) {
        viewModelScope.launch {
            try {
                serverRepository.addServer(name, url, token)
                // Automatically test connection
                val servers = servers.value
                val newServer = servers.lastOrNull()
                if (newServer != null) {
                    testConnection(newServer.id)
                }
            } catch (e: Exception) {
                // Handle error
            }
        }
    }
    
    fun updateServer(id: Long, name: String, url: String, token: String?) {
        viewModelScope.launch {
            serverRepository.updateServer(id, name, url, token)
        }
    }
    
    fun deleteServer(id: Long) {
        viewModelScope.launch {
            serverRepository.deleteServer(id)
        }
    }
    
    fun testConnection(serverId: Long) {
        viewModelScope.launch {
            val success = serverRepository.testConnection(serverId)
            // Status is updated in the repository
        }
    }
    
    fun syncAll