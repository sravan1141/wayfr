# WAYFR — INDOOR INTELLIGENCE PLATFORM
## MASTER PROMPT & COMPLETE PROJECT SPECIFICATION
### Version 1.0 | Full Build Reference Document

---

> **HOW TO USE THIS DOCUMENT**
> This is the single source of truth for building Wayfr end-to-end.
> Hand this entire document to any AI coding assistant, developer, or team.
> Each section is ordered by build priority. Never skip a section —
> every feature listed here has a dependency on the section before it.

---

## TABLE OF CONTENTS
1. Product Vision & Philosophy
2. Enhanced Feature Set (Complete)
3. User Roles & Authentication Architecture
4. Visual Localization Engine (Core Technology)
5. Operator Venue Imaging System
6. AR Guidance System (Hero Feature)
7. Child Safety System
8. Ad Management System
9. Admin Dashboard & Analytics
10. QR Experience (No-App Mode)
11. Scale, Performance & Security Architecture
12. Privacy & Compliance Framework
13. UI/UX Design System
14. Tech Stack & Infrastructure
15. Build Execution Order (Phase by Phase)
16. API Contract Reference
17. Database Schema Reference
18. Deployment & DevOps
19. Testing & QA Checklist
20. What to Build in Each Session (AI Prompt Chunks)

---

## 1. PRODUCT VISION & PHILOSOPHY

**Wayfr** is a world-deployable indoor navigation and venue intelligence platform.
It serves three primary users — Visitors, Operators, and Admins — across malls,
stadiums, hospitals, airports, exhibitions, and any large indoor venue.

### Core Philosophy
- **Visual-first localization**: The camera feed is always the primary source of
  truth for user position. Every other sensor is a fallback or supplement.
- **No expensive hardware**: No proprietary BLE beacons required. Operators scan
  their venue with a standard smartphone camera. The 3D map is built from that scan.
- **AR is the hero**: The camera AR guidance is not a gimmick — it is the primary
  navigation mode. Arrows appear anchored to the real floor in the live feed.
- **Zero friction entry**: Scanning a QR code gives full navigation in a browser.
  No app install required for basic use.
- **Child safety is non-negotiable**: The system actively monitors child-parent
  separation and routes both parties toward each other in real time.
- **Privacy by default**: All position computation happens on-device. Only
  anonymized telemetry reaches the server. No personal movement data is stored.
- **Global scalability**: Multi-tenant, multi-region, supports 100,000+ concurrent
  users across thousands of venues worldwide.

### What Makes Wayfr Better Than Google Maps Indoor
- Google Maps indoor relies on crowd-sourced Wi-Fi data and lacks real-time AR overlay
- Wayfr uses Visual SLAM matched against operator-captured point clouds for sub-50cm accuracy
- Wayfr's AR arrows are anchored to the physical floor using depth estimation — not just compass-based overlays
- Wayfr knows your floor from barometer + visual confirmation, not just Wi-Fi
- Wayfr has operator-managed live stall data, payment-gated visibility, and real-time ad layers
- Wayfr's child safety system has no equivalent in any mapping product

---

## 2. ENHANCED FEATURE SET (COMPLETE)

### 2A. Core Navigation Features
- [ ] AR camera guidance with floor-anchored path dots and directional arrows
- [ ] Map-view guidance (2D top-down with animated user dot)
- [ ] Simple arrow-only mode for low-end devices or poor lighting
- [ ] Turn-by-turn instruction panel below AR/map view
- [ ] Automatic mode switching when camera confidence drops below 55%
- [ ] Staircase/escalator/elevator detection with automatic re-routing
- [ ] Floor transition guidance — animated floor-change instruction card
- [ ] Multi-floor routing (path can cross 3+ floors with elevator nodes)
- [ ] Route recalculation triggered by: position drift, stationary 12s off-path, QR rescan, floor change
- [ ] Accessibility routing: wheelchair path avoids stairs/escalators; uses lifts only
- [ ] Distance countdown in meters, steps-remaining count, and ETA in seconds
- [ ] Destination arrival confirmation with celebratory bot animation

### 2B. Location Detection (Enhanced)
- [ ] Visual SLAM frame matching against operator point cloud (primary, 30cm accuracy)
- [ ] Wi-Fi fingerprint zone matching (secondary, 3-5m accuracy)
- [ ] IMU dead-reckoning between camera frames (bridge, ~1m per 10s drift)
- [ ] Barometer floor detection (floor-level accuracy)
- [ ] QR code instant anchor (100% accuracy, resets all other sensors)
- [ ] Confidence fusion engine combines all 5 signals with weighted average
- [ ] Confidence score displayed live in AR HUD
- [ ] Low-confidence state triggers bot prompt to look at a sign or scan QR
- [ ] Background position update when app is minimized (for child safety)
- [ ] Cold start localization: on first open, user is prompted to scan nearest QR

### 2C. Venue Discovery
- [ ] Nearby shop cards sorted by walking distance
- [ ] Category filter chips (Food, Fashion, Health, Entertainment, Services)
- [ ] Search by shop name, category, cuisine, brand
- [ ] Voice search ("Take me to the nearest Starbucks")
- [ ] Suggested "heavy-hitting" venues based on popularity at current time
- [ ] Opening hours shown per shop (operator-managed)
- [ ] Shop rating, photos, and description (operator-uploaded)
- [ ] "What's near me" ambient mode with auto-refreshing list as user walks

### 2D. Critical Services (always pinned, always visible)
- [ ] Men's restroom — nearest, with distance; gender-symbol highlighted in blue
- [ ] Women's restroom — nearest, with distance; gender-symbol highlighted in pink
- [ ] Gender-neutral/accessible restroom
- [ ] First aid / medical room
- [ ] Exit gates (numbered, with distance to each)
- [ ] Emergency exits (highlighted red)
- [ ] Prayer room
- [ ] Baby feeding room / nursing room
- [ ] ATM / cash point
- [ ] Information desk
- [ ] Lost & found
- [ ] Parking entrance/exit
- [ ] All critical services bypass the payment-gate — always visible even if venue subscription lapses

### 2E. QR Code System
- [ ] Each building gets a unique QR (encodes: venueId, buildingId, floorId, zoneId, anchorCoords)
- [ ] QR stickers placed at: each entrance, each elevator lobby, each staircase landing, every 30m in corridors
- [ ] Scanning any QR instantly anchors position and opens navigation
- [ ] QR scan works in browser (PWA, no app install)
- [ ] QR scan in-app gives full AR guidance
- [ ] QR can encode a specific destination (e.g., scan QR on a shop's door = instant navigation TO that shop for a friend)
- [ ] QR codes are regeneratable by admin per building without affecting existing scanned sessions
- [ ] QR analytics: which QRs are scanned most, heat map of scan density per floor

---

## 3. USER ROLES & AUTHENTICATION

### 3A. Role Hierarchy
```
SUPER ADMIN (Wayfr company)
  └── ADMIN (per venue/mall owner)
        ├── SENIOR OPERATOR (all floors, full edit)
        ├── OPERATOR (assigned floors, limited edit)
        ├── AD MANAGER (ads only, no map edit)
        └── SECURITY STAFF (read-only, child alerts only)

VISITOR (end user)
  └── CHILD PROFILE (linked to parent visitor account)
```

### 3B. Visitor Authentication
- Email + password with bcrypt hashing (min cost factor 12)
- Phone OTP as primary for low-friction signup
- Biometric: Face ID (iOS), Fingerprint (Android) via WebAuthn / FIDO2
- Social auth: Google Sign-In, Apple Sign-In (required for iOS App Store)
- Guest mode: no account, QR-only access, no child safety features
- JWT access token (15-minute expiry) + refresh token (30-day, HttpOnly cookie)
- Token rotation on every refresh
- Session invalidation on suspicious location jump (teleportation detection)
- MFA optional for accounts with child profiles registered

### 3C. Visitor Profile Data
- Display name, avatar
- Linked child profiles (name, age, device identifier, emergency contacts)
- Visit history (venue, date, duration) — stored locally, opt-in to cloud sync
- Saved destinations / favourites
- Navigation preferences (accessibility mode on/off, preferred language, unit m/ft)
- Privacy settings: data sharing granularity, analytics opt-out
- Account deletion with full data purge (GDPR Article 17 compliant)

### 3D. Operator Authentication
- Email + password, mandatory MFA (TOTP authenticator app)
- Invite-only: Admin generates invite link (single-use, 48h expiry)
- Device binding: first login on a device requires admin approval
- Session logs: all logins recorded with device fingerprint, IP, timestamp
- Forced re-auth every 8 hours during active imaging session
- Operator can be suspended by admin without deletion (preserves audit log)

### 3E. Admin Authentication
- Email + password + mandatory hardware security key (YubiKey or passkey)
- All admin actions are audit-logged (who, what, when, old value, new value)
- Admin cannot delete their own account
- Super Admin can impersonate Admin for support (logged, time-limited)

### 3F. Child Profile Registration (Visitor flow)
- Parent registers child profile in their account: name, age, photo (optional)
- Parent registers child's device identifier (device GUID, not phone number)
- Emergency contacts: minimum 1 (name + phone, verified by SMS)
- Child Safety PIN: 4-digit PIN child can enter to confirm identity to security
- Parent can set "safe zone" radius (default 50m) — alert fires if exceeded
- Child's device shows simplified UI with large text and bot-only guidance
- Child device cannot disable location sharing once child mode is activated

### 3G. Security Layers Throughout Auth
- All passwords: bcrypt cost 12, never stored plain
- All tokens: signed RS256 JWT, verified server-side every request
- Rate limiting: 5 failed logins = 15-minute lockout, escalating
- CAPTCHA on registration and after 3 failed logins
- SQL injection prevention: parameterized queries everywhere (ORM enforced)
- XSS prevention: Content Security Policy headers, all user input sanitized
- CSRF: SameSite=Strict cookies + CSRF token header on state-changing requests
- HTTPS enforced everywhere, HSTS preload
- Certificate pinning in native iOS/Android apps

---

## 4. VISUAL LOCALIZATION ENGINE

This is the most critical technical system. It determines where the user is.
Get this right first. Everything else depends on it.

### 4A. How It Works (Step by Step)

**During Operator Imaging (offline, run once per venue):**
1. Operator walks the entire floor at normal walking pace, phone camera active
2. App captures video frames at 10fps
3. On each frame: feature point extraction using ORB (Oriented FAST and Rotated BRIEF) or SuperPoint neural descriptor
4. Feature points matched frame-to-frame to compute camera motion (visual odometry)
5. Bundle adjustment builds a sparse 3D point cloud of the environment
6. Point cloud is densified using Multi-View Stereo (MVS)
7. Each 3D point stores: XYZ coordinates, visual descriptor, associated frame IDs
8. Floor plan graph is built: nodes = rooms/zones, edges = corridors/transitions
9. Each POI annotated by operator is geo-locked to its nearest 3D point cluster
10. Data compressed and uploaded to Wayfr servers as a venue "map package"

**During User Navigation (real-time, per user):**
1. User opens app or scans QR
2. Camera stream starts immediately
3. Frame matcher runs every 200ms: extract features from live frame, query against stored point cloud using approximate nearest-neighbour search (FAISS or FLANN)
4. Top-K matching points return candidate poses (position + orientation)
5. PnP (Perspective-n-Point) solver computes exact camera pose from matched points
6. RANSAC filters outliers
7. Result: position X,Y,Z (metres from venue origin) + heading (degrees) + confidence score
8. Position fused with Wi-Fi RSSI zone, barometer floor reading, IMU delta using Kalman filter
9. Fused position fed to pathfinding engine
10. AR overlay rendered at correct real-world positions using camera pose

### 4B. Confidence Scoring
```
Score = (
  visualMatch * 0.45 +
  qrAnchor * 0.25 +        // 1.0 if QR scanned in last 60s, else 0
  wifiZone * 0.15 +
  barometerFloor * 0.10 +
  imuDelta * 0.05
) * 100

>85% = High confidence (green indicator, AR active)
60-85% = Medium (amber, AR active with warning)
<60% = Low (red, switch to arrow mode, prompt user to rescan QR)
```

### 4C. Floor Detection Logic
```
1. Barometer reads atmospheric pressure
2. Pressure delta from baseline (ground floor reading, stored per venue) 
   maps to altitude: every ~8.5Pa drop = 1m rise
3. Altitude buckets mapped to floor heights (operator sets floor heights during setup)
4. Visual frame confirms floor: ceiling/wall features differ per floor
5. Elevator: rapid pressure change + stationary IMU = elevator transition detected
6. Staircase: step-frequency IMU signature + slow pressure change = stairs
7. On floor change: pathfinding graph switches to new floor subgraph
8. Visual re-localization on new floor against that floor's point cloud
```

### 4D. Recalculation Triggers
- User stationary for 12+ seconds and off-path by >3m → "Are you lost?" prompt
- Confidence drops below 55% for 3+ consecutive frames → switch to arrow mode
- User taps "Recalibrate" button → re-run feature matching from scratch
- QR code scanned → instant full confidence reset
- Floor change detected → re-localize on new floor point cloud
- Route deviation by >5m from planned path → recalculate route silently
- App returns from background → check if position has drifted, re-verify with visual match

### 4E. iOS-Specific Implementation Notes
- Use ARKit for camera pose estimation on iOS (available since iOS 11)
- ARKit's world tracking provides camera pose every frame natively
- Fuse ARKit pose with our stored venue point cloud for absolute positioning
- ARKit handles: feature detection, IMU fusion, environment mesh
- Wayfr adds: venue-specific relocalization, pathfinding, POI overlay
- Use `ARWorldTrackingConfiguration` with `environmentTexturing: .automatic`
- For floor detection: use `CMAltimeter` for barometric pressure
- For Wi-Fi RSSI: use `CNCopyCurrentNetworkInfo` (requires location permission)
- Background location: `CLLocationManager` with `allowsBackgroundLocationUpdates = true` (for child safety only, with explicit user consent)

### 4F. Android-Specific Implementation Notes
- Use ARCore for camera pose estimation on Android (available on most devices 2017+)
- `Session` with `WORLD_TRACKING` mode
- For devices without ARCore: fall back to OpenCV-based visual odometry
- For floor detection: use `SensorManager.SENSOR_DELAY_NORMAL` for TYPE_PRESSURE
- Wi-Fi RSSI: `WifiManager.startScan()` with `WifiManager.SCAN_RESULTS_AVAILABLE_ACTION`
- Background: `ForegroundService` with ongoing notification for child safety

---

## 5. OPERATOR VENUE IMAGING SYSTEM

### 5A. Pre-Imaging Setup (Operator does once per venue)
1. Admin creates venue in Wayfr Admin Portal: name, address, venue type, country
2. Admin creates building within venue: name, number of floors, floor heights in metres
3. Admin assigns operator(s) to the venue with imaging permission
4. System generates: venue ID, building ID, set of floor IDs, QR code package
5. Operator downloads venue imaging app (same Wayfr app, operator mode)
6. Operator selects venue + building + floor to start imaging

### 5B. Imaging Session UI (what operator sees on screen)

**Top HUD (always visible during capture):**
- REC indicator (red pulsing dot) — live when capturing
- Frame count (e.g., "1,247 frames")
- Feature points detected (e.g., "4,832 pts") — goes green when sufficient
- Current coverage % of this floor
- Overlap quality indicator (Poor/Fair/Good/Excellent) — must be Good or better
- Battery level warning if below 20%
- Storage warning if below 500MB

**Live viewfinder annotations (drawn on camera feed):**
- Green semi-transparent overlay on already-captured zones
- Blue outline box on currently-scanning zone
- Red hatching on zones with poor overlap (need re-scan)
- Yellow arrow pointing toward next unscanned area ("walk here →")
- White dots on detected feature points (toggleable, for advanced operators)
- Depth heat map overlay (optional): colours indicating distance from camera
- Floor grid overlay showing spatial reference

**Operator Guidance System (voice + visual):**
- Audio cue: "Good coverage, keep walking" / "Please slow down" / "Turn around, missed area"
- Walking speed indicator: Green if 0.5–1.5 m/s (ideal), amber if too fast/slow
- Lighting quality indicator: warns if too dark or overexposed for feature detection
- "Overlap needed" indicator: shows when camera must see an area seen previously
  to stitch the 3D model together correctly

### 5C. Annotation During Imaging (Operator taps to tag)

While walking and capturing, operator can tap anywhere on screen to annotate:

**Shop/POI Tag:**
- Tap shop entrance → form opens: Name, Category, Floor, Zone, Photo (take or upload)
- Multiple photos encouraged: storefront, interior, signage
- System geo-locks tag to the 3D point at that camera position
- Shop is immediately searchable after upload
- Fields: Name, Category, Sub-category, Opening hours, Phone, Website, Payment methods

**Elevator Tag:**
- Tap elevator doors → mark as "Elevator"
- Specify: which floors it serves (checkboxes), dimensions (for accessibility routing)
- System creates floor-transition node in navigation graph linking this elevator's entry on each floor
- Operator should capture elevator doors from both inside corridor AND inside elevator (for visual matching)

**Escalator Tag:**
- Mark direction: Up / Down / Bidirectional
- Specify: which two floors it connects
- System creates directional transition node (escalator nodes are one-way)
- Captures both top and bottom of escalator

**Staircase Tag:**
- Mark: open stairs vs enclosed stairwell
- Specify: which floors it connects, whether accessible
- System creates transition node (excluded from accessibility routing unless marked accessible)

**QR Anchor Tag:**
- Operator places physical QR sticker at column/wall
- Taps to scan QR with app
- System records: which 3D point cluster this QR maps to (sub-cm accuracy anchor)
- Minimum QR density: 1 per 30m corridor length, 1 per entry/exit, 1 per elevator lobby

**Restroom/Critical Service Tag:**
- Subcategories: Men, Women, Accessible, Baby Care, First Aid, Exit, Emergency Exit,
  Prayer Room, ATM, Info Desk, Lost & Found, Nursing Room, Parking
- These tags are ALWAYS visible to users regardless of payment status

**Photo Sphere Capture:**
- At key decision points (intersections, landmarks), operator triggers 360 panorama capture
- App guides operator to rotate in place for full 360 coverage
- Panorama stored as equirectangular image, linked to that 3D position
- Users can view this panorama ("Look around") when navigation pauses

**Zone Boundary Tag:**
- Operator draws zone boundaries (tap four corners) to define: Zone A, Zone B, etc.
- Zones used for: ad targeting, analytics heat maps, operator access restrictions

### 5D. Visual Continuity Between Floors
This is critical — the navigation graph must be seamlessly connected across floors.

**Continuity Rules:**
1. Before imaging Floor 2, operator MUST complete Floor 1 with >85% coverage
2. At each elevator: operator images both sides of doors on Floor 1, then rides elevator to Floor 2, images both sides of doors on Floor 2 — the door visual features create the link
3. At staircases: operator images bottom landing, walks UP while capturing, images top landing
4. System detects "floor-linking nodes" automatically when it recognizes the same physical feature (elevator doors, staircase handrails) across floor scans
5. If continuity link is not found: system alerts "Floor connection incomplete at Elevator B — please re-scan"
6. 3D coordinate systems are stitched using floor heights + visual overlap at transitions

### 5E. Quality Gates (System enforces before publish)
- Minimum floor coverage: 80% (configurable per venue type)
- Minimum feature point density: 500 points per 100m² 
- Minimum overlap quality: Good or better throughout
- All elevators/escalators/staircases: must have transition nodes tagged on both floors they connect
- Minimum QR anchors: 1 per 30m (system highlights corridors with insufficient anchors)
- All critical service tags present (system warns if no Men's WC, Women's WC, or Exit tagged)
- At least 3 photo spheres per floor
- Visual continuity verified: all floors connected in navigation graph
- Operator submits for review → Admin approves before venue goes live
- Admin can reject with specific feedback (e.g., "F2 northeast corner insufficient coverage")

### 5F. Re-Imaging & Map Updates
- Partial re-imaging: operator can re-scan only a specific zone (e.g., after renovation)
- System merges new scan with existing map, preserving unchanged areas
- Stall added: operator images new stall and tags it; no full re-scan needed
- Stall removed: admin/operator marks stall as "closed" — immediately removed from user map
- Full re-imaging: required if >30% of venue layout changes
- Recommended re-imaging frequency: every 6 months (or after renovation)
- Lighting change detection: system flags if new capture features don't match stored map (seasonal lighting, new decorations) — triggers partial re-imaging recommendation

---

## 6. AR GUIDANCE SYSTEM (HERO FEATURE)

### 6A. What the User Sees (Pixel-Level Detail)

**Layer 1 — Live Camera Feed (base)**
The actual camera viewfinder. Full screen. No processing delay visible to user.

**Layer 2 — Floor Path (anchored to real world)**
- Glowing dot trail: dots appear ON the floor in perspective, getting smaller toward the horizon
- Dot colour: indigo (#6366f1) at user's feet, transitioning to teal (#14b8a6) toward destination
- Dots pulse softly (opacity 0.7→1.0→0.7 in 1.5s cycle)
- Dot size: 18px at feet, scaling down by perspective to ~4px at horizon
- Dots spaced every 0.5m of real-world floor distance
- When path turns: dots curve around the corner
- When path goes through elevator/stairs: dots end at the transition point with a special icon

**Layer 3 — Directional Arrow (the key UI element)**
- Large chevron arrow rendered in 3D perspective, hovering 1.5m above the floor in the real world
- Arrow colour: white with indigo glow
- Arrow animates: bounces forward 4px in the direction of travel (0.8s cycle)
- Arrow updates in real-time as heading changes
- Arrow fades when destination is less than 5m away (no longer needed)
- Secondary smaller arrows at decision points (turns): appear 10m before the turn
- Turn arrow appears on the correct wall/corner in AR space

**Layer 4 — Destination Marker**
- When destination is in line of sight: a glowing ring + destination name label hovers above it
- Ring pulses (scale 0.9→1.1→0.9) in green
- Distance countdown inside ring: "32m"
- When out of sight: a compass-style indicator at screen edge points toward it

**Layer 5 — POI Labels (contextual)**
- Shops within 20m that are NOT the destination: subtle frosted-glass name label floating above their entrance
- Labels fade in at 20m, brighten at 10m, fade when user passes
- Only 3 POI labels max visible at once to avoid clutter

**Layer 6 — Critical Service Indicators**
- Men's WC: blue 🚹 pill always visible at screen edge if WC is off-screen
- Women's WC: pink 🚺 pill always visible at screen edge
- Exit: green arrow pill
- First Aid: red cross pill
- These never disappear — they orbit the screen edge pointing toward their location

**Layer 7 — Ad Overlay (non-intrusive)**
- Slim frosted-glass banner at TOP of screen (above navigation content)
- Appears for 5 seconds, fades out gracefully
- Never covers the floor path or directional arrow
- Max 1 ad per 60 seconds
- Ad format: icon + title + subtitle + floor badge
- Ad close button always present (user can dismiss immediately)
- Ad targeting: served by user's current floor + zone + category preferences

**Layer 8 — Warning Overlays**
- "Staircase ahead 15m" — amber pill appears 15m before stairs
- "Take elevator — floor change required" — full-width amber card if path crosses floor
- "Recalibrating..." — spinner with frosted background when confidence drops
- "Low light — switching to arrow mode" — when camera feed too dark for SLAM

**Layer 9 — Guide Bot**
- Floating bot avatar (40px circle, indigo-purple gradient, animated "face")
- Positioned: bottom-right, above the ETA HUD
- Speech bubble appears for 4 seconds with contextual guidance
- Bot messages:
  - Start: "Found you! Let's go to [destination] 🎯"
  - Straight: "Walk straight for [X]m"
  - Turn: "Turn [left/right] at the [landmark] ahead"
  - Elevator: "Take the elevator to Floor [X]. I'll guide you after!"
  - Stairs: "There are stairs ahead. Want me to route via elevator? ♿"
  - Near: "Almost there! [destination] is just [X]m away 🎉"
  - Arrived: "You've arrived! Enjoy [destination] ✨"
  - Lost: "Hmm, let me find you again. Look at any sign or QR! 🔍"
  - Child mode: "Walk to the bright arrow! Mummy/Daddy is close! 😊"
- Bot character has idle animation (gentle float 6px, 4s cycle)
- Bot has blinking animation on "eyes" (SVG face with blinking ellipses)

### 6B. AR Rendering Technology

**iOS:**
- ARKit `ARSCNView` for camera + 3D scene rendering
- `SCNNode` for each AR element (path dots, arrows, destination markers)
- Real-world positions computed from venue coordinate system → ARKit world coordinates
- `ARFrame.camera.projectionMatrix` used to project 3D points to 2D screen
- Depth occlusion: if venue depth map available, dots behind walls are hidden

**Android:**
- ARCore `ArSceneView`
- Anchor nodes placed at real-world coordinates
- `Pose` objects from our position engine placed into ARCore session

**Cross-platform (React Native / Flutter):**
- ViroReact (React Native) or flutter_arkit/arcore_flutter_plugin
- Custom shader for glowing path dots
- All AR elements defined in a scene graph updated at 60fps

**Web (PWA for QR scan use):**
- WebXR API (`navigator.xr.requestSession('immersive-ar')`)
- Supported on Chrome Android 81+, not supported on iOS Safari (use fallback)
- iOS Safari fallback: overlay arrows on 2D camera feed using `getUserMedia` + Canvas API
- Arrow direction computed from compass heading + map bearing (no true AR depth, but effective)

### 6C. Arrow Modes (User Can Switch)
1. **AR Camera Mode** (default): Full AR with floor dots and hovering arrow
2. **Map Mode**: 2D top-down floor map with animated user position dot + route line
3. **Arrow Mode** (fallback): Full-screen compass arrow + distance + turn instructions, no camera

Mode auto-switches:
- To arrow mode: when camera feed SLAM confidence < 55% for 5s OR lighting too dark
- To map mode: user manually selects OR device has no ARCore/ARKit
- Back to AR: when confidence returns to >75%

### 6D. Routing Engine
- **Algorithm**: Modified A* on a weighted navigation graph
- **Graph nodes**: 
  - Room/zone centroids
  - Doorway midpoints
  - Elevator entry/exit on each floor
  - Staircase top/bottom landings
  - Escalator entry/exit
  - Corridor intersections
  - QR anchor points (also serve as routing waypoints)
- **Edge weights**: 
  - Distance in metres (primary)
  - Congestion penalty (if live crowd density data available)
  - Accessibility penalty: stairs have infinity weight in accessibility mode
- **Multi-floor routing**: Graph spans all floors; elevator/staircase edges connect subgraphs
- **Recalculation**: O(n log n) for typical mall graph (< 500 nodes); runs in <50ms on device
- **Route caching**: Computed routes cached for 30s; invalidated on significant position change

---

## 7. CHILD SAFETY SYSTEM

### 7A. Registration Flow (Parent sets up in advance)
1. Parent logs into Wayfr app → Profile → Child Safety → Add Child
2. Enter: child's name, age, photo (optional)
3. Select child's device:
   - Option A: Install Wayfr on child's device, link via QR code shown in parent app
   - Option B: Register child device's GUID manually
4. Set emergency contacts (name + phone, verified by SMS OTP)
5. Set safe zone radius (default 50m; range 10–200m)
6. Set child mode PIN (4-digit, child can show to security to prove identity)
7. Child mode appearance: large text, large arrows, bright colours, bot-only guidance
8. System confirms: "Child safety active when both devices are in the same venue"

### 7B. Activation Logic
- Child safety activates automatically when:
  - Parent and child both have Wayfr open inside the same venue
  - Both devices have location permission granted
  - Child's device is registered to the parent's account
- System continuously calculates distance between parent position and child position
- Distance calculated on-server using anonymised position tokens (not raw coords)

### 7C. Separation Alert Flow
```
T+0s: Distance exceeds safe zone threshold (default 50m)
      → Parent phone: amber alert banner "Priya is 58m away — tracking"
      → Child phone: nothing visible yet (background monitoring)

T+0s to T+30s: Grace period — alert escalates only if distance keeps growing
               (avoids false alarms from brief separation at store)

T+30s: Distance now >70m AND still growing
       → Parent phone: ALERT — full-screen amber card
         Shows: child name, last seen location, distance, map view
         Shows: "Guide me to child" button + "Alert security" button
       → Child phone: "Stay here, your parent is coming!" message on screen
         Shows: large bot avatar with friendly message
       → Venue security staff app: notification with child name + location + parent location

T+60s: Alert sent to emergency contacts via SMS if parent hasn't confirmed "I found them"
```

### 7D. Dual Routing System
- **Child's route**: Routes child to parent's live position
  - Path updates every 3 seconds as parent moves
  - Bot guides with child-friendly language and large arrows
  - Child's screen shows: large arrow, "Walk this way!", distance to parent, bot character
  - NO map shown to child — only bot + arrow to prevent confusion
  - Audio guidance: "Turn left here", "Keep walking!", "Almost there!"

- **Parent's route**: Routes parent to child's live position
  - Path updates every 3 seconds as child moves
  - Standard AR guidance but with amber-tinted overlay to indicate emergency mode
  - Shows both positions on 2D mini-map
  - Distance countdown: "Priya is 45m away — 38m — 22m — 8m"

- **Security's view**: 
  - Top-down 2D map showing both positions as colour-coded dots
  - Route from nearest security guard to child's position
  - Shows child's photo (if registered), name, and PIN for verification

### 7E. Reunion Confirmation
- Both positions within 5m → alert auto-clears
- Celebratory animation on both devices: confetti + "Found! 🎉"
- Emergency contacts notified: "Priya has been found safe"
- Security staff: "Alert resolved — no further action needed"
- Incident log saved to admin dashboard (anonymous summary, no raw positions)

### 7F. Privacy Notes for Child Safety
- Child's position is ONLY shared with: their parent's account, venue security during active alert
- Position data deleted 1 hour after alert resolution
- No child position data stored in any analytics or third-party systems
- Parents can disable child safety at any time
- Child's device shows clear "Location sharing active" indicator always

---

## 8. AD MANAGEMENT SYSTEM

### 8A. Ad Creation (Operator/Admin)
Ad fields:
- Title (max 40 chars)
- Subtitle (max 70 chars)
- Icon/emoji or image (square, max 256×256px)
- Action URL (optional — tap to open)
- Targeting scope (one or more): 
  - All users in this building
  - Specific floor(s)
  - Specific zone(s)
  - Specific category (users navigating to Food, Fashion, etc.)
  - Users within 50m of this stall
- Schedule: start date/time, end date/time
- Budget/impression cap: max impressions per day, max per user per session
- Approval status: Pending / Approved / Rejected / Paused

### 8B. Ad Delivery Rules
- Max 1 ad shown every 60 seconds of AR navigation
- Ad appears as: slim frosted banner at top of AR view, 5 seconds duration
- Smooth fade in (0.3s) and fade out (0.3s)
- NEVER blocks: navigation arrow, path dots, destination marker, critical service pills
- User can tap ✕ to dismiss immediately
- Same ad cannot be shown to same user more than 3× per session
- Ads from direct competitors of current destination suppressed within 100m
- No ads in: child mode AR, emergency/safety alerts, low-confidence recalibration
- Floor-specific targeting: user on Floor 2 only sees Floor 2 ads (and building-wide ads)

### 8C. Ad Analytics (Real-Time)
Per ad:
- Total impressions
- Unique users reached
- Dismissal rate (% who tapped ✕ immediately)
- Engagement rate (% who tapped the ad to open)
- Impression-by-floor breakdown
- Impression-by-time-of-day graph
- Revenue attribution (if ad links to an offer and user visits the stall)

Admin can see:
- All ads across all operators in a venue
- Revenue from ad placements
- Top-performing ads this week

### 8D. Ad Approval Workflow
1. Operator/Ad Manager uploads ad creative
2. System auto-checks: image size, text length, prohibited content keywords
3. Admin receives notification: "New ad pending review"
4. Admin reviews in portal: approve, reject (with reason), or request edit
5. Operator notified of decision
6. Approved ads become active at scheduled start time

---

## 9. ADMIN DASHBOARD & ANALYTICS

### 9A. Real-Time Stats (Live Dashboard)
- Current active users in venue (right now, live count)
- Users per floor (breakdown, live)
- Active AR sessions vs map sessions vs arrow sessions
- Active navigation sessions (destination breakdown: top 10 destinations being navigated to right now)
- Alerts active (child safety, emergency, low-confidence hotspots)
- System health: localization server response time, API error rate, map-match confidence average

### 9B. Historical Analytics (Time-Range Selectable)

**Visitor Statistics:**
- Total unique visitors per day/week/month
- Peak hours heatmap (time × day grid)
- Average session duration
- Repeat visitor rate
- Entry point distribution (which QR/entrance most used)
- Floor transition frequency (how many users went from Floor 1 to Floor 2, etc.)
- Dwell time per zone (how long users spend in each area)

**Navigation Statistics:**
- % of sessions using AR vs Map vs Arrow mode
- Average navigation accuracy (confidence score distribution)
- Most navigated-to destinations
- Drop-off points (where users abandon navigation)
- QR scan frequency per anchor (identifies under-served areas)
- Search queries (top searches, failed searches, zero-result searches)

**Shop Performance:**
- Unique visitors per shop per day
- Navigation sessions ending at each shop (foot traffic attributable to Wayfr)
- Time-in-zone per shop
- Search appearances (how many times shop appeared in search results)
- Ad-to-visit conversion (if ad shown → user later navigated to that shop)

**Child Safety Statistics:**
- Separation incidents per day/week (count only, no personal data)
- Average resolution time
- QR anchor density recommendation (areas with most incidents = need more anchors)

### 9C. Stall/Venue Management
- Add venue: name, address, type, country, timezone, currency
- Add building: floors, floor heights, map upload (optional for reference)
- Assign operators: select user, choose venue, set permissions, set floor access
- Stall management: list view with status (Active, Expiring Soon, Expired, Paused)
- Payment validity: set expiry date per stall; expired stalls auto-hidden from user map
- Bulk operations: renew all expiring this month, pause all stalls in Zone A, etc.
- QR generation: generate and download QR package for a venue (PDF with all QRs labelled)
- Venue publish/unpublish: take a venue offline for maintenance without deleting
- Clone venue: duplicate a venue's settings for a sister property

### 9D. Operator Access Management
- Invite operator: enter email → system sends invite link (48h expiry)
- Set permissions per operator:
  - [✓/✗] Venue imaging
  - [✓/✗] Add/edit stalls
  - [✓/✗] Remove stalls
  - [✓/✗] Manage ads
  - [✓/✗] View analytics
  - [✓/✗] View child safety alerts
  - Floor scope: All / [specific floors]
  - Zone scope: All / [specific zones]
- Suspend operator (temporarily blocks access, preserves data)
- Revoke operator (permanent, transfers their data to admin)
- Audit log: all operator actions timestamped and stored for 1 year

---

## 10. QR EXPERIENCE (NO-APP MODE)

### 10A. What Happens When User Scans a QR
1. Camera scans QR sticker on venue wall
2. QR URL format: `https://wayfr.app/v/{venueId}/{buildingId}/{floorId}/{zoneId}/{anchorId}`
3. Browser opens Wayfr PWA
4. PWA loads venue map package for this venue (cached after first load)
5. Position instantly anchored from QR data: building, floor, zone known with 100% accuracy
6. User sees: "You are in [Venue Name] · [Building] · Floor [X] · Zone [Y]"
7. User presented with:
   - Search bar ("Where do you want to go?")
   - Critical services row (WC, Exit, First Aid)
   - Nearby shops list sorted by distance
   - Category chips

### 10B. QR AR Mode (Browser-Based)
- On Android Chrome: full WebXR AR if hardware supports it
- On iOS Safari: camera feed via `getUserMedia` + canvas arrow overlay (iOS limitation)
- Arrows overlay on live camera using compass heading + stored venue bearing
- Path dots are 2D perspective-drawn on canvas (not true AR, but visually guides correctly)
- Bot appears as 2D overlay in bottom-right corner

### 10C. QR Session Persistence
- QR session persists for 2 hours in localStorage
- If user closes browser and reopens within 2 hours: position re-estimated from Wi-Fi fingerprint
- After 2 hours: user prompted to scan QR again to re-anchor
- QR session can be upgraded to full account by signing in

---

## 11. SCALE, PERFORMANCE & SECURITY ARCHITECTURE

### 11A. Concurrency Design
**Target**: 100,000 concurrent users across all venues; up to 10,000 per single venue

**Position Processing:**
- Position computation runs ON-DEVICE (no server round-trip per frame)
- Only: route requests, POI data, ad serving, analytics events go to server
- Route requests: lightweight (graph query, <50ms server-side, <200ms round-trip)
- Analytics: batched, sent every 30s, fire-and-forget

**Map Data:**
- Venue map packages (point clouds) stored on CDN
- Compressed to <50MB per floor using quantization + Draco compression
- Cached on device after first download; updated only when venue operator re-uploads
- CDN serves from nearest edge node (Cloudflare or AWS CloudFront)
- Map package versioned: device checks version hash on app open, downloads delta if changed

**WebSocket (for real-time features):**
- Child safety position sharing
- Live stall status updates (stall added/removed by operator)
- Live user count for admin dashboard
- Each user on one WebSocket connection to their regional server
- WebSocket server: horizontally scaled, stateless, backed by Redis pub/sub

**Database:**
- Primary: PostgreSQL (multi-region primary-replica)
- Cache: Redis (session tokens, rate limits, real-time counts, position pub/sub)
- Analytics: ClickHouse (append-only, column-store, handles billions of events)
- Venue map files: Object storage (S3-compatible)

### 11B. API Rate Limiting
- Navigation route requests: 60 per minute per user
- Search: 30 per minute per user
- Auth endpoints: 5 per minute per IP
- Admin bulk operations: 10 per minute per admin
- Rate limit headers returned on every response: X-RateLimit-Remaining, X-RateLimit-Reset

### 11C. Security Architecture

**Network Layer:**
- All traffic HTTPS with TLS 1.3 minimum
- HSTS with preload, max-age 1 year
- Certificate pinning in native apps
- WAF (Web Application Firewall) in front of all API endpoints
- DDoS protection at CDN edge (Cloudflare / AWS Shield)

**Application Layer:**
- All inputs validated server-side (schema validation with Zod/Joi)
- All SQL via ORM with parameterized queries (never string concatenation)
- Output encoding for all user-generated content rendered in HTML
- Content Security Policy: strict-dynamic, no unsafe-inline
- Subresource Integrity on all CDN-loaded scripts

**Venue Data Layer:**
- Each tenant's data isolated in separate database schemas
- Cross-tenant data access: impossible by design (foreign keys reference tenant ID)
- Operator can only query their assigned venue's data (enforced server-side, not just UI)
- Admin can query their venue(s) but not other admins' venues
- Super admin: full access but all actions audit-logged

**Encryption:**
- Data at rest: AES-256 (database encryption, S3 server-side encryption)
- Data in transit: TLS 1.3
- Child position data: additionally encrypted with per-user key derived from account password (server cannot read raw child position, only delta/alert computation)
- Passwords: bcrypt cost 12
- JWTs: RS256 (asymmetric; private key never leaves auth service)
- API keys (for operator integrations): stored as SHA-256 hash, shown only once at creation

**Audit & Compliance:**
- All admin/operator actions: logged to append-only audit table (cannot be deleted)
- Log retention: 1 year minimum
- GDPR: right to access, right to erasure, data portability endpoints
- User data deletion: cascading delete on all tables, CDN cache purged, event store anonymized
- Cookie consent: GDPR-compliant consent banner on PWA
- Age gate: users under 13 cannot create accounts (date of birth collected at registration)

---

## 12. PRIVACY & COMPLIANCE FRAMEWORK

### 12A. Data Minimisation Principles
- User precise location: NEVER stored on server. Only anonymized zone-level position stored for analytics.
- Camera feed: NEVER transmitted. All visual processing on-device.
- Child positions: encrypted, deleted 1 hour post-alert
- Wi-Fi RSSI data: used only for position estimation, not stored
- Venue map scans: stored as point cloud (geometric data, no personal images of people)

### 12B. Permissions Required (and Why)
| Permission | Why Needed | When Requested |
|---|---|---|
| Camera | AR view and visual localization | When starting AR navigation |
| Location (fine) | Wi-Fi fingerprint zone matching | After user consents explicitly |
| Location (background) | Child safety distance monitoring | Opt-in child safety registration |
| Motion/Accelerometer | IMU dead-reckoning, step counting | On app install (background) |
| Pressure sensor | Floor detection via barometer | On app install (background) |
| Microphone | Voice search | Only when user taps mic button |
| Notifications | Child safety alerts | After child safety registration |
| Network | All data fetch | Always required |

### 12C. GDPR / PDPB (India) / CCPA Compliance
- Privacy policy: plain-language, max 1000 words summary, full legal version available
- Cookie consent: categories (Essential, Analytics, Advertising) — user can decline non-essential
- Data processing agreement: offered to all venue operators (B2B)
- Data Protection Officer: contact listed in app settings
- Breach notification: automated detection → DPO notified within 1h → users notified within 72h

---

## 13. UI/UX DESIGN SYSTEM

### 13A. Design Personality
**Tone:** "Precision-noir with warmth" — dark, technical, confident on the outside; warm, helpful, almost playful when the user is being guided.

**Inspiration:** Apple Maps meets Nothing Phone meets Linear — obsessively precise, dark-native, every pixel justified.

**The one unforgettable thing:** The AR guidance feels like the floor is lit up for you. The path dots look like they're actually painted on the venue floor. That's the aha-moment.

### 13B. Color System
```
--bg-0:      #08080f   (deepest background)
--bg-1:      #0f0f1a   (card background)
--bg-2:      #14141f   (elevated card)
--bg-3:      #1e1e2c   (hover/active state)
--border-0:  rgba(255,255,255,0.06)
--border-1:  rgba(255,255,255,0.10)
--border-2:  rgba(255,255,255,0.18)

--text-0:    #f0eee8   (primary text)
--text-1:    #9d9b93   (secondary text)
--text-2:    #5a5855   (muted/label text)

--indigo:    #6366f1   (primary brand)
--indigo-l:  #818cf8   (lighter brand)
--indigo-xl: #c7d2fe   (very light brand)
--teal:      #14b8a6   (secondary accent)
--green:     #22c55e   (success, active, arrival)
--amber:     #f59e0b   (warning, child alert)
--red:       #ef4444   (danger, emergency)
--pink:      #ec4899   (women's services)
--blue:      #3b82f6   (men's services)
```

### 13C. Typography
```
Display / Headings: Syne (700, 800) — geometric, distinctive, architectural
Body / UI: DM Sans (300, 400, 500) — clean, warm, readable at small sizes
Monospace / Data: DM Mono (400, 500) — numbers, coordinates, distances
```

### 13D. Motion Principles
- All screen transitions: 350ms cubic-bezier(0.4, 0, 0.2, 1) — slide from right
- Cards entering view: staggered translateY(20px) → 0 + opacity 0→1
- AR dots: pulsing opacity + subtle scale
- Bot avatar: continuous float animation 6px up/down, 4s cycle
- Arrows in AR: bounce forward 4px in direction of travel, 0.8s cycle
- Staircase warning card: slide up from bottom, amber pulse border
- Child alert: full-screen amber flash on first appearance, then steady banner
- Confidence score: animated number increment, bar fill slides left to right
- Stats on admin dashboard: numbers count up from 0 on first load
- Progress bar (operator scan): smooth width transition, 1s ease

### 13E. Key Screens & Their Components

**Splash / Role Select:**
- Full bleed dark background
- Animated gradient orbs (blur filter, float animation)
- App logo (SVG compass/location hybrid) floating above title
- Three role buttons: Visitor, Operator, Admin
- Each role button has icon, title, subtitle, chevron

**User Home:**
- Status bar (always present)
- Greeting + live location pill (green dot pulsing)
- Search bar (full width, with mic icon)
- Mini floor map (170px tall, canvas-rendered, real-time user dot)
  - Floor toggle buttons (F1/F2/GF) overlaid top-right
  - Accuracy indicator overlaid top-left
- Critical services row (4 cards: Men WC, Women WC, First Aid, Exit)
- "Near you" horizontal scroll of shop cards
- Each shop card: icon, name, distance, "AR Guide" link
- Bottom tab bar: Home, AR, QR Scan, Child Safe, Profile

**AR Guidance:**
- Full-screen camera feed (base layer)
- Status bar overlaid at top (dark, transparent)
- Back button (top-left)
- Destination pill (top-center)
- Confidence indicator (top-right)
- Ad banner (if active, top, under status bar)
- Floor-anchored path dots (canvas overlay)
- Directional arrow (3D hovering, canvas/AR node)
- Destination ring with distance (AR node)
- Bot avatar + speech bubble (bottom-right, above HUD)
- Critical service pills (bottom, horizontal scroll)
- ETA HUD panel (bottom 160px): destination name, floor, step cards, mode toggle

**Operator Imaging:**
- Full-screen camera (base)
- Live stats overlay: coverage %, feature points, overlap quality, speed indicator
- Scan guide text ("Walk here →")
- Floor progress pills (horizontal scroll: Ground ✓, F1 ✓, F2 [active], F3...)
- Coverage % progress bar
- Annotation buttons row: + Shop, + Elevator, + Stairs, + QR, + Photo, + WC
- Record button (centre, large, pulsing red ring when recording)
- Frame capture count below record button

**Admin Dashboard:**
- Header: venue name, live user count
- 2×2 stat grid: Users Today, Active Now, AR Sessions, Ad Impressions
  - Each stat: large number, label, mini sparkline chart, change indicator
- Stall list: name, zone, status dot, actions (Edit, Renew, Pause)
- Operator management section: each card showing name, role, permissions, actions
- Analytics tabs: Overview / Navigation / Shops / Ads / Safety
- Each analytics tab: charts + key metrics

**Child Safety:**
- Active alert banner (amber, pulsing icon)
- 2D mini-map showing parent + child positions with route between them
- Distance countdown (large, updating in real-time)
- Phase timeline: Separation Detected → Both Notified → Routing Active → Resolved
- Child info cards: last seen location, time elapsed, distance
- "Alert Security" button (always visible during active alert)
- Timeline of events (scrollable, timestamped)

**Profile:**
- Avatar + name + email
- Badges: venues visited, sessions completed
- Menu items: Child Profiles, Navigation Preferences, Privacy Settings,
  Visit History, Language, Accessibility, About, Sign Out
- Each item: icon (coloured background), title, subtitle, chevron

---

## 14. TECH STACK & INFRASTRUCTURE

### 14A. Mobile App
```
Framework:   React Native (Expo with bare workflow for native module access)
Language:    TypeScript throughout
State:       Zustand (lightweight, no boilerplate)
Navigation:  React Navigation v6
AR:          ViroReact (React Native AR, wraps ARKit + ARCore)
Camera:      react-native-vision-camera (frame processor for visual SLAM)
Maps/Canvas: react-native-skia (GPU-accelerated 2D, for floor map + AR overlays)
Networking:  Axios + React Query (caching + background refetch)
WebSocket:   Socket.io client
Storage:     MMKV (fast key-value, for cached map data)
Biometrics:  react-native-biometrics (Face ID / Fingerprint)
QR:          react-native-vision-camera + Vision Camera QR plugin
Animations:  Reanimated 3 + Gesture Handler
i18n:        react-i18next (English, Hindi, Arabic, Tamil, Spanish, French, German, Japanese — at launch)
```

### 14B. Web PWA (QR scan experience)
```
Framework:   Next.js 14 (App Router)
Language:    TypeScript
Styling:     Tailwind CSS + CSS Modules for custom animations
AR Web:      WebXR API + Three.js (for Android Chrome AR)
iOS Fallback: getUserMedia + HTML5 Canvas (compass-based overlay)
PWA:         next-pwa, service worker for offline map cache
State:       Zustand
```

### 14C. Backend API
```
Runtime:     Node.js 20 LTS
Framework:   Fastify (faster than Express, built-in schema validation)
Language:    TypeScript
ORM:         Prisma (type-safe, migrations, multi-schema multi-tenant)
Auth:        Custom JWT service (RS256) + Passport.js strategies
WebSocket:   Socket.io with Redis adapter (horizontal scaling)
Queue:       BullMQ + Redis (background jobs: map processing, notifications)
Validation:  Zod (request/response schemas, shared with frontend)
Logging:     Pino (structured JSON logs) → CloudWatch / Datadog
API Docs:    OpenAPI 3.0 auto-generated from Fastify schemas
```

### 14D. Visual SLAM Processing Server
```
Language:    Python 3.11
Libraries:   OpenCV (feature extraction), Open3D (point cloud), COLMAP (SfM pipeline)
ML:          SuperPoint / SuperGlue (neural feature matching, better than ORB in low light)
Runtime:     FastAPI (Python) as internal microservice
Compute:     GPU instances (NVIDIA T4) for map building; CPU for real-time matching
Queue:       Celery + Redis (async map processing jobs)
Storage:     S3-compatible (compressed point cloud output)
```

### 14E. Databases
```
Transactional: PostgreSQL 15 (primary-replica, multi-AZ)
Cache:         Redis 7 (cluster mode, 3 shards)
Analytics:     ClickHouse (columnar, for event ingestion + queries)
Search:        PostgreSQL full-text search (sufficient for shop name search)
               Upgrade to Meilisearch if needed for fuzzy/multilingual search
Files:         S3 (venue maps, shop photos, operator uploads, QR PDFs)
```

### 14F. Infrastructure
```
Cloud:      AWS (primary) + GCP (backup + SLAM compute)
CDN:        Cloudflare (edge cache for map packages, PWA assets)
Containers: Docker + Kubernetes (EKS)
CI/CD:      GitHub Actions → ECR → EKS (zero-downtime rolling deploy)
Secrets:    AWS Secrets Manager
Config:     AWS Parameter Store
Monitoring: Datadog (APM, logs, dashboards, alerts)
Errors:     Sentry (frontend + backend)
Regions:    us-east-1 (primary), eu-west-1 (GDPR EU), ap-south-1 (India), ap-southeast-1 (SEA)
```

---

## 15. BUILD EXECUTION ORDER (PHASE BY PHASE)

### ⚠️ CRITICAL RULE FOR ALL AI BUILD SESSIONS
> Every session begins by reading this document in full.
> State which phase and step you are starting.
> Complete one step fully before moving to the next.
> Never skip steps — each has dependencies on the step before.

---

### PHASE 0: FOUNDATION (Week 1-2)
Build nothing visual yet. Set up the project skeleton.

**Step 0.1 — Monorepo Setup**
- Init monorepo with Turborepo or Nx
- Packages: `apps/mobile`, `apps/web`, `apps/admin`, `packages/api`, `packages/shared`, `services/slam`
- Configure TypeScript paths, shared tsconfig, ESLint, Prettier

**Step 0.2 — Shared Package**
- TypeScript types: all entity types (Venue, Building, Floor, Stall, User, etc.)
- Zod schemas for all API request/response shapes
- Constants: confidence thresholds, distances, timing values
- Utilities: distance calculation, coordinate transforms, date formatting

**Step 0.3 — Database Schema**
- Implement full Prisma schema (see Section 17)
- Run initial migration
- Seed: 1 test venue, 2 floors, 5 stalls, 3 users (admin, operator, visitor)

**Step 0.4 — Auth Service**
- JWT issuer (RS256 keypair generation)
- Register, login, refresh, logout endpoints
- Biometric challenge endpoint (WebAuthn)
- MFA TOTP setup/verify endpoints
- Role/permission middleware

**Step 0.5 — Core API Scaffold**
- Fastify server with: error handler, request logger, CORS, rate limiter, helmet
- Route groupings: /auth, /venues, /stalls, /navigation, /ads, /analytics, /users
- Health check endpoint
- OpenAPI docs endpoint

---

### PHASE 1: VENUE & OPERATOR (Week 3-4)
Build the data layer before any UI.

**Step 1.1 — Venue CRUD API**
- Create/read/update/delete venue
- Create/update building
- Create/update floor (with height metadata)
- Assign operator to venue

**Step 1.2 — Stall CRUD API**
- Create stall (with payment expiry)
- Update stall (location, metadata, photo)
- Soft-delete stall (marks hidden, preserves analytics)
- Auto-hide expired stalls (cron job, runs every hour)
- Stall search endpoint (full-text on name + category)

**Step 1.3 — Operator Map Upload API**
- Upload point cloud package (chunked multipart upload, max 500MB per floor)
- Upload floor annotation JSON (POI tags, transition nodes, QR anchors)
- Trigger SLAM processing job
- Webhook: notify admin when processing complete / failed

**Step 1.4 — Navigation Graph API**
- Store and serve navigation graph per floor
- Multi-floor graph merge endpoint
- Route computation endpoint: given start node + destination node → ordered waypoints
- Accessibility-filtered route endpoint

**Step 1.5 — QR Generation API**
- Generate QR package for venue (all floors × all anchor points)
- Return: QR images as base64 + label metadata
- Download as PDF (server-side: PDFKit or Puppeteer)

---

### PHASE 2: SLAM SERVICE (Week 5-7)
This is the hardest phase. Take the most time here.

**Step 2.1 — Video Frame Ingestion**
- SLAM service accepts: video file or frame stream
- Extracts frames at 10fps
- Runs ORB feature extraction on each frame
- Outputs: feature descriptors per frame

**Step 2.2 — Incremental SfM (Structure from Motion)**
- Frame-to-frame matching using FLANN matcher
- Essential matrix computation (camera motion estimation)
- Bundle adjustment (Ceres Solver or g2o)
- Sparse point cloud output per session

**Step 2.3 — Dense Reconstruction**
- Multi-View Stereo on sparse cloud
- Point cloud densification
- Point cloud filtering (remove outliers with statistical analysis)
- Apply POI anchors from operator annotation to 3D points

**Step 2.4 — Map Package Generation**
- Compress point cloud: Draco compression (typically 10:1 ratio)
- Build descriptor index for fast nearest-neighbour search (FAISS IVF index)
- Bundle: compressed point cloud + FAISS index + navigation graph + POI data + QR anchors
- Upload bundle to S3
- Notify API server: map package ready

**Step 2.5 — Real-Time Localization Endpoint**
- Given: set of feature descriptors from live camera frame
- Query FAISS index: find top-100 matching 3D points
- PnP solver: compute camera pose
- Return: X, Y, Z, heading, confidence score
- Target latency: <80ms p95

---

### PHASE 3: MOBILE APP — OPERATOR (Week 8-9)
Build operator app first — it populates data needed for user app.

**Step 3.1 — Operator Auth & Venue Selection**
- Login screen (email + password + TOTP)
- Venue list (venues assigned to this operator)
- Building + floor selection

**Step 3.2 — Imaging Session Screen**
- Camera viewfinder (react-native-vision-camera)
- Live HUD overlay: coverage %, feature count, speed, overlap quality
- Coverage map overlay on viewfinder (canvas, green/blue/red zones)
- Recording start/stop button
- Frame capture pipeline → upload to SLAM service

**Step 3.3 — Annotation Tools**
- Tap-to-annotate gesture on viewfinder
- Annotation form drawer (Shop, Elevator, Stairs, QR, WC, Photo)
- Shop form: name, category, photos, hours
- Transition form: elevator/staircase, floors connected
- QR scanner integration: tap QR button → scan → anchor registered
- Photo sphere capture (360° guided capture with completion indicator)

**Step 3.4 — Floor Progress & Quality Check**
- Floor switcher pill row
- Per-floor quality report screen: coverage map, quality metrics, missing elements list
- Submit for review flow
- Re-scan capability (mark areas for re-imaging)

**Step 3.5 — Operator Stall Management**
- Stall list for assigned floors
- Add stall (without re-imaging — GPS/map-tap placement)
- Edit stall (name, hours, photos, category)
- Set payment expiry
- Mark stall as temporarily closed

---

### PHASE 4: MOBILE APP — USER (Week 10-12)

**Step 4.1 — Splash + Auth Screens**
- Role selector (Visitor / Operator / Admin)
- Visitor registration + login
- Biometric setup flow
- Guest mode entry
- Child profile registration flow (under parent account)

**Step 4.2 — Home Screen**
- Greeting + live location pill
- Search bar (with debounced live search to API)
- Mini floor map (canvas-rendered, animated user dot)
- Floor toggle
- Critical services row
- Nearby shops horizontal scroll
- Tab bar navigation

**Step 4.3 — Visual Localization (Core)**
- Camera stream start on AR screen entry
- Frame processor (VisionCamera frame processor plugin)
- Feature extraction in JavaScript (using JS port of ORB or WebAssembly module)
- HTTP call to SLAM localization endpoint every 200ms
- Confidence score update
- Wi-Fi scan + send to zone-matching endpoint
- Barometer reading + floor detection
- IMU delta computation
- Kalman filter fusion (all 5 signals → fused position)
- Position update propagation to route engine + AR renderer

**Step 4.4 — AR Rendering**
- Canvas overlay on camera view (react-native-skia)
- Floor path dots: perspective-correct, pulsing
- Directional arrow: bouncing animation, updates with heading
- Destination ring: when LOS, pulsing green
- Off-screen indicators: POI compass arrows at screen edges
- Ad overlay: top of screen, fade in/out animation
- Bot character: SVG face, float animation, speech bubble

**Step 4.5 — Map Mode & Arrow Mode**
- 2D floor map renderer (canvas, from navigation graph data)
- Animated user dot with heading indicator
- Route line on map (animated dash)
- Zoom/pan (gesture handler)
- Arrow mode: full-screen directional arrow + distance + instruction text

**Step 4.6 — ETA HUD & Step Cards**
- Destination name + floor
- Navigating status pill
- Step cards: turn-by-turn instructions (scroll horizontally)
- Mode toggle row (AR / Map / Arrow)
- Progress bar: completion % of route

**Step 4.7 — Routing & Recalculation**
- Initial route request to API on navigation start
- Route stored locally
- Waypoint tracking: advance to next waypoint when within 3m
- Recalculation triggers (see Section 4D)
- Staircase/elevator detection → route re-query with transition
- Floor change animation card

**Step 4.8 — Critical Services & POI**
- WC / First Aid / Exit always pinned to screen
- POI label rendering in AR (within 20m)
- Critical service tap → start navigation to that service

**Step 4.9 — QR Scanner Screen**
- Camera view with QR detection frame
- Scanning animation (moving scan line)
- On QR detected: haptic feedback + immediate position anchor + navigation open

---

### PHASE 5: CHILD SAFETY (Week 13)

**Step 5.1 — Child Profile Management**
- Parent app: Add child profile form
- Link child device via QR code
- Emergency contact management
- Safe zone radius setting

**Step 5.2 — Position Sharing (WebSocket)**
- Parent and child devices both send position to venue-specific WebSocket room
- Server computes distance between parent and child every 3 seconds
- Separation threshold alert logic

**Step 5.3 — Alert System**
- Push notification to parent when separation detected
- WebSocket event to child device (switches to child-mode UI)
- Security staff WebSocket event (alert card on their view)
- SMS to emergency contacts after 60s unresolved

**Step 5.4 — Dual Routing**
- Child routing: route to parent's latest position
- Parent routing: route to child's latest position
- Both routes update every 3s as positions change
- Reunion detection → alert clear → celebratory animation

**Step 5.5 — Child Mode UI**
- Large font AR view
- Large glowing arrows
- Bot with audio guidance (text-to-speech)
- No map view (too complex for children)
- Clear "I'm safe" button (sends confirmation to parent)

---

### PHASE 6: ADMIN DASHBOARD (Week 14-15)

**Step 6.1 — Admin Web App Setup**
- Next.js 14 project
- Auth: admin login + MFA
- Layout: sidebar navigation + main content area

**Step 6.2 — Analytics Dashboard**
- Real-time stat cards (WebSocket-updated)
- Historical charts (recharts or Chart.js)
- Floor heatmap (canvas-rendered dwell time visualization)
- Navigation mode breakdown (AR vs Map vs Arrow pie chart)

**Step 6.3 — Venue & Stall Management**
- Venue CRUD UI
- Building + floor management
- Stall list with status indicators
- Bulk operations (renew, pause, archive)
- Payment expiry management

**Step 6.4 — Operator Management**
- Operator invite flow
- Permission editor (granular toggles per capability)
- Audit log viewer (filterable, searchable)
- Suspend/revoke controls

**Step 6.5 — Ad Management**
- Ad list with status badges
- Ad creation form (targeting, schedule, creative)
- Approval queue (pending ads to approve/reject)
- Ad analytics per ad

**Step 6.6 — Map Management**
- View uploaded floor scans (coverage map thumbnail)
- Approve/reject operator submitted maps
- Request re-imaging (with specific floor + reason)
- QR package download per venue

---

### PHASE 7: AD SYSTEM (Week 16)

**Step 7.1 — Ad Serving Engine**
- Given: user position (floor + zone) + current timestamp + user session ID
- Query: ads targeting this floor/zone, active right now, not yet capped for this user
- Return: highest-priority matching ad
- Record impression in ClickHouse

**Step 7.2 — Ad Delivery in App**
- Subscribe to ad channel on navigation start
- Receive ad events from server (push via WebSocket)
- Render ad overlay with fade-in/out animation
- Record dismiss event if user taps ✕
- Record engagement event if user taps ad

**Step 7.3 — Ad Analytics**
- Real-time impression counter
- Dashboard charts: impressions/hour, engagement rate, floor breakdown

---

### PHASE 8: POLISH, TESTING, INTERNATIONALISATION (Week 17-18)

**Step 8.1 — i18n**
- All UI strings extracted to translation keys
- Languages at launch: English, Hindi, Arabic (RTL support!), Tamil, Telugu, Spanish, French

**Step 8.2 — Accessibility**
- VoiceOver / TalkBack: all interactive elements have accessibility labels
- Minimum touch target 44×44 points (iOS HIG)
- Minimum contrast ratio 4.5:1 for all text
- Wheelchair routing tested end-to-end

**Step 8.3 — Offline Mode**
- Venue map: cached on first download, works offline
- Navigation: works fully offline if map cached (no server needed for routing)
- Stall data: cached, shows "last updated X min ago" if stale
- Search: local fuzzy search on cached stall index if offline

**Step 8.4 — Performance Optimization**
- AR frame processor: <16ms budget (60fps), profile and optimize hot path
- Map bundle lazy loading: download floors on demand
- Image lazy loading with progressive blur placeholders
- Code splitting: operator/admin code never loaded by visitor

**Step 8.5 — E2E Testing**
- Detox (React Native E2E): visitor login → search shop → start AR → arrive
- Playwright (Web E2E): QR scan PWA → navigate to WC
- Operator E2E: login → start imaging → annotate shop → submit
- Admin E2E: view analytics → invite operator → manage ad

---

### PHASE 9: LAUNCH PREPARATION (Week 19-20)

**Step 9.1 — App Store Submission**
- iOS: App Store Connect, privacy manifest, screenshot set (6.9" iPhone required)
- Android: Google Play Console, content rating questionnaire
- Both: age rating, privacy policy URL, support URL

**Step 9.2 — Security Audit**
- OWASP Top 10 review
- Penetration test (external vendor or automated: Snyk, Dependabot)
- Privacy audit: verify no personal data leaks in logs or analytics

**Step 9.3 — Monitoring Setup**
- Datadog dashboards: API latency, error rates, SLAM confidence averages
- PagerDuty alerts: p99 latency >2s, error rate >1%, child safety service down
- Synthetic monitoring: ping health endpoints every 60s from each region

**Step 9.4 — Onboarding Docs**
- Admin quick-start guide (PDF)
- Operator imaging walkthrough video + written guide
- Venue QR placement guide (with diagram showing recommended sticker positions)
- API documentation for enterprise integrations

---

## 16. API CONTRACT REFERENCE

### Authentication
```
POST /auth/register         { name, email, phone, password, role }
POST /auth/login            { email, password } → { accessToken, refreshToken }
POST /auth/refresh          { refreshToken } → { accessToken }
POST /auth/logout           (invalidates refresh token)
POST /auth/mfa/setup        → { secret, qrCode }
POST /auth/mfa/verify       { totp } → { verified }
POST /auth/biometric/challenge → { challenge }
POST /auth/biometric/verify { credential } → { accessToken }
DELETE /auth/account        (GDPR: purge all personal data)
```

### Venues
```
GET  /venues                → [Venue]
POST /venues                { name, address, type, country }
GET  /venues/:id            → Venue
PUT  /venues/:id            { ...fields }
GET  /venues/:id/buildings  → [Building]
POST /venues/:id/buildings  { name, floors, floorHeights[] }
GET  /venues/:id/qr-package → PDF download stream
```

### Navigation
```
POST /navigate/locate       { venuId, descriptors[], wifiRSSI[], pressure } → { x, y, floor, heading, confidence }
POST /navigate/route        { venueId, buildingId, fromNode, toNode, accessible? } → { waypoints[], distance, eta }
GET  /navigate/graph/:floorId → NavigationGraph
POST /navigate/qr-anchor    { qrId } → { x, y, floor, zone, heading }
```

### Stalls
```
GET  /stalls?venueId&floor&zone&category&q → [Stall]
POST /stalls                { venueId, floorId, zoneId, name, category, hours, photos[] }
PUT  /stalls/:id
DELETE /stalls/:id          (soft delete)
GET  /stalls/:id/analytics  → { visits, searches, adConversions }
```

### Ads
```
GET  /ads/serve?venueId&floor&zone&userId → Ad | null
POST /ads                   { venueId, targeting, creative, schedule }
POST /ads/:id/impression    { userId, sessionId }
POST /ads/:id/dismiss       { userId }
POST /ads/:id/engage        { userId }
GET  /ads/:id/analytics     → AdAnalytics
PUT  /ads/:id/status        { status: approved|rejected|paused }
```

### Child Safety
```
POST /child-safety/profiles         { parentUserId, childName, childAge, deviceId }
POST /child-safety/link-device      { profileId, deviceId, verificationCode }
GET  /child-safety/status/:venueId  → { active, childPosition, parentPosition, distance }
POST /child-safety/alert            { profileId, venueId } (server-auto-triggered, not client)
POST /child-safety/resolve          { alertId }
```

### Analytics
```
GET  /analytics/live?venueId               → { activeUsers, perFloor, arSessions, alerts }
GET  /analytics/visitors?venueId&from&to   → VisitorStats
GET  /analytics/navigation?venueId&from&to → NavigationStats
GET  /analytics/shops?venueId&from&to      → ShopStats
POST /analytics/events                     [Event[]] (batch ingest, fire-and-forget)
```

---

## 17. DATABASE SCHEMA REFERENCE

```sql
-- TENANCY
Venue         { id, name, address, type, country, timezone, ownerId, createdAt }
Building      { id, venueId, name, floorsCount, createdAt }
Floor         { id, buildingId, level, heightMetres, mapPackageUrl, mapVersion, status }
Zone          { id, floorId, name, boundary: GeoJSON polygon }

-- PEOPLE
User          { id, email, phone, name, passwordHash, role, mfaSecret, createdAt }
OperatorAccess{ id, userId, venueId, permissions: JSONB, floorScope: int[], suspended }
ChildProfile  { id, parentUserId, name, age, deviceId, safeZoneMetres, emergencyContacts: JSONB }

-- VENUE CONTENT
Stall         { id, floorId, zoneId, name, category, subcategory, description, paymentExpiry, status, photos: JSONB, hours: JSONB, nodeId }
POIAnchor     { id, floorId, type, name, nodeId, x, y, z, photos: JSONB }
TransitionNode{ id, buildingId, type, connectedFloors: int[], nodeIds: JSONB }
QRAnchor      { id, floorId, zoneId, nodeId, x, y, z, qrCode, scansCount }

-- NAVIGATION
NavGraph      { id, floorId, nodes: JSONB, edges: JSONB, version }

-- ADS
Ad            { id, venueId, creatorId, title, subtitle, iconUrl, actionUrl, targeting: JSONB, schedule: JSONB, budget: JSONB, status, approvedBy }
AdImpression  { id, adId, userId (hashed), sessionId, floor, zone, timestamp }

-- CHILD SAFETY
ChildAlert    { id, profileId, venueId, detectedAt, resolvedAt, resolutionMinutes }

-- ANALYTICS (ClickHouse, append-only)
Event         { eventId, venueId, userId (anonymized), sessionId, eventType, properties: JSONB, floor, zone, timestamp }

-- AUDIT
AuditLog      { id, actorId, actorRole, action, entityType, entityId, oldValue: JSONB, newValue: JSONB, timestamp, ipAddress }
```

---

## 18. DEPLOYMENT & DEVOPS

### CI/CD Pipeline
```
1. Developer pushes to feature branch
2. GitHub Actions: lint + type-check + unit tests (must pass)
3. PR opened → staging deploy auto-triggered
4. Reviewer tests on staging
5. Merge to main → production deploy (rolling update, zero downtime)
6. Post-deploy: synthetic test suite runs against production
7. If synthetic fails → auto-rollback triggered
```

### Environment Strategy
```
Local:      Docker Compose (all services locally)
Staging:    Single-region, reduced replicas, real data (anonymized)
Production: Multi-region, full replicas, real-time monitoring
```

### Secrets Management
```
Never in code. Never in git.
All secrets in AWS Secrets Manager.
Injected at runtime via Kubernetes secrets (from external-secrets-operator).
Rotation: JWT keypairs rotate monthly (automated). DB passwords rotate quarterly.
```

---

## 19. TESTING & QA CHECKLIST

### Per-Feature QA Gates
Before any feature is marked done, it must pass:
- [ ] Unit tests written (min 80% branch coverage)
- [ ] Integration test with real database
- [ ] API endpoint tested via Postman collection
- [ ] UI rendered correctly on: iPhone SE (small), iPhone 15 Pro (large), Pixel 6 (Android)
- [ ] Accessibility: VoiceOver walkthrough recorded
- [ ] Performance: frame rate measured during AR (must maintain 30fps minimum)
- [ ] Security: input fields tested with XSS payloads (should sanitize/reject)
- [ ] Offline: feature degrades gracefully when offline (no crash, clear error message)

### Pre-Launch Security Checklist
- [ ] All API endpoints require authentication (no unprotected routes except /health and /auth/register)
- [ ] Rate limiting active on all endpoints
- [ ] SQL injection test on all search inputs
- [ ] XSS test on all user-generated content display
- [ ] CSRF token verified on all state-changing operations
- [ ] JWT expiry and refresh flow tested
- [ ] Child data storage verified: no raw positions in logs
- [ ] GDPR data deletion tested: account deletion wipes all personal data
- [ ] Penetration test report reviewed and findings resolved

---

## 20. WHAT TO BUILD IN EACH AI SESSION

Use this section to instruct an AI coding assistant precisely per session.
Start every session with: *"Read the Wayfr master prompt fully. I am building Phase X, Step Y."*

### SESSION FORMAT (always follow this):
```
[START OF SESSION PROMPT]
Read this entire master prompt document first.
Today we are building: Phase [X], Step [Y.Z]: [Step Name]
Current state: [what is already built]
This session must output: [specific deliverable]
Technology to use: [stack items from Section 14]
Do not build: [anything outside this step]
When done, summarize: what was built, what comes next.
[END OF SESSION PROMPT]
```

### Session 1 — Monorepo Setup
"Build the monorepo with Turborepo. Create packages: apps/mobile (React Native Expo bare), apps/web (Next.js 14), apps/admin (Next.js 14), packages/shared (TypeScript types + Zod schemas), packages/api (Fastify). Configure shared tsconfig and eslint. Do not build any features yet."

### Session 2 — Database & Auth
"Build the Prisma schema from Section 17. Write migrations. Build the auth service: register, login, JWT issue/refresh/revoke, TOTP MFA setup, role middleware. Write unit tests for all auth flows."

### Session 3 — Venue & Stall API
"Build all venue, building, floor, and stall CRUD endpoints from Section 16. Include: operator assignment, payment expiry auto-hide cron, stall search. Write integration tests."

### Session 4 — SLAM Service Foundation
"Build the Python SLAM service using FastAPI. Implement: video frame ingestion, ORB feature extraction with OpenCV, frame-to-frame matching with FLANN, basic bundle adjustment. Output: sparse point cloud JSON. Do not implement dense reconstruction yet."

### Session 5 — SLAM Dense + Packaging
"Extend the SLAM service: dense point cloud from sparse, FAISS index build, Draco compression, map package upload to S3. Implement the real-time localization endpoint (given descriptors → PnP pose → X,Y,Z,heading,confidence). Target <80ms p95."

### Session 6 — Navigation Graph
"Build the navigation graph API. Store graphs in PostgreSQL as JSONB. Implement A* routing on multi-floor graph with elevator/staircase transition nodes. Build accessibility-filtered route endpoint. Write unit tests for routing."

### Session 7 — Operator App (Imaging)
"Build the React Native operator imaging screen using react-native-vision-camera. Show camera viewfinder, live HUD (coverage %, feature count, speed, overlap), coverage zone overlay on canvas. Send frames to SLAM service. Do not build annotation tools yet."

### Session 8 — Operator Annotation Tools
"Add annotation tools to operator app: tap-to-annotate gesture, shop form drawer, elevator/stairs form, QR scanner, photo sphere capture. Store annotations and send to API on session complete."

### Session 9 — User Auth & Home Screen
"Build visitor auth screens (register, login, biometric) with role selector splash. Build the home screen: greeting, location pill, search bar, mini floor map (canvas), critical services row, nearby shops scroll, tab bar."

### Session 10 — Visual Localization on Device
"Implement the device-side localization pipeline in the React Native app: camera frame processor, feature extraction (WASM ORB module), HTTP call to SLAM endpoint, Wi-Fi RSSI fetch, barometer reading, Kalman filter fusion. Expose fused position to app state."

### Session 11 — AR Rendering
"Build the AR overlay using react-native-skia on the camera view. Render: floor path dots (perspective-correct, pulsing), directional arrow (bouncing), destination ring (when in view), off-screen edge indicators. Connect to fused position state."

### Session 12 — Bot + Ad Overlay
"Add the guide bot character (SVG face, float animation, contextual messages) to the AR view. Add the ad overlay (top banner, fade in/out, 5s duration, max 1 per 60s). Connect to ad serving API."

### Session 13 — ETA HUD, Modes & Routing
"Build the ETA HUD panel: destination name, step cards, mode toggle. Build map mode (2D canvas floor map, animated user dot, route line). Build arrow mode (full-screen compass arrow). Implement route recalculation triggers."

### Session 14 — Child Safety
"Build child profile management UI. Implement WebSocket position sharing. Build server-side separation detection and alert logic. Build dual routing (child to parent, parent to child). Build child-mode AR UI. Build security staff alert view."

### Session 15 — Admin Dashboard
"Build the Next.js admin app. Implement: analytics dashboard (live stats via WebSocket, historical charts), stall management, operator invite/permission management, venue management. Connect to all relevant APIs."

### Session 16 — Ad System
"Build ad creation form, targeting configuration, scheduling, approval workflow in admin. Build ad serving engine (targeting query + impression cap check). Build ad analytics charts."

### Session 17 — QR PWA
"Build the Next.js PWA for QR scan experience. On QR URL open: show venue name + floor + zone, search bar, critical services, nearby shops. Implement WebXR AR on Android Chrome, canvas-arrow fallback on iOS Safari."

### Session 18 — i18n, Accessibility, Polish
"Extract all UI strings to i18n keys. Add English, Hindi, Arabic (RTL), Tamil translations. Audit accessibility labels. Polish animations: AR dots, bot float, screen transitions, ad fade. Optimize AR frame processor to <16ms."

### Session 19 — Offline Mode & Performance
"Implement venue map caching (MMKV). Test full offline navigation. Code split: operator/admin code excluded from visitor bundle. Lazy-load floor maps. Profile and optimize hot paths."

### Session 20 — Testing & Deployment
"Write Detox E2E tests (visitor flow, operator flow). Write Playwright E2E (web/admin). Set up GitHub Actions CI/CD pipeline. Configure Kubernetes deployment manifests. Configure Datadog monitoring + PagerDuty alerts. Run security audit checklist."

---

## APPENDIX A: DECISIONS LOG
*(Record all architectural decisions made during build here)*

| Date | Decision | Reason | Alternatives Considered |
|---|---|---|---|
| - | Visual SLAM over BLE beacons | No hardware cost, operator-scannable | BLE beacons (expensive, maintenance), UWB (too expensive at scale) |
| - | React Native over Flutter | Larger ecosystem, better AR library support (ViroReact) | Flutter (better performance, fewer AR options) |
| - | Fastify over Express | 3× faster, built-in schema validation, TypeScript-first | Express (larger community but slower), Hono (newer, less ecosystem) |
| - | PostgreSQL + ClickHouse over single DB | Transactional vs analytical workloads need different engines | Single PostgreSQL (doesn't scale for analytics at 100k users) |
| - | On-device SLAM matching | Privacy (camera never leaves device), no per-frame server cost | Server-side matching (lower device load but privacy risk + cost) |

---

## APPENDIX B: KNOWN LIMITATIONS & FUTURE ROADMAP

### V1 Limitations
- iOS Safari WebXR not supported → canvas arrow fallback (not true AR in browser)
- Very dark venues (parking, cinema) reduce SLAM accuracy → arrow mode fallback
- Dynamic obstacles (temporary stalls, crowds) not reflected in map until re-imaging
- SLAM accuracy degrades in highly repetitive environments (long identical corridors)

### V2 Roadmap (post-launch)
- Crowd density mapping: aggregate anonymized positions to show "crowded areas" on map
- Live stall updates: operator adds stall on phone → immediately appears on user map (no re-imaging)
- Voice-first navigation: full hands-free mode using voice commands
- Wayfinding for visually impaired: audio-only navigation with haptic feedback
- Multi-venue itinerary: "Plan my day across 3 venues in this mall"
- Social: share live location with a friend inside the venue
- Retailer analytics API: allow stalls to access their own visit analytics via API
- AR product information: point camera at a product → show info, price, reviews
- Stadium mode: gate guidance, seat finding, event schedule integration
- Hospital mode: department navigation, appointment room finder

---

*End of Wayfr Master Prompt — Version 1.0*
*Every section is actionable. Every step is ordered. Every decision is justified.*
*Build in order. Test each phase before advancing. Ship with confidence.*


---

# ══════════════════════════════════════════════════════════════════
# SECTION 21: DEVICE PRIVACY — COMPLETE ENFORCEMENT SPECIFICATION
# ══════════════════════════════════════════════════════════════════
# This section overrides and extends Section 12.
# Every rule here is MANDATORY, not optional.
# Any feature that conflicts with these rules must be redesigned.
# ══════════════════════════════════════════════════════════════════

## 21.1 THE CORE PRIVACY PROMISE (Non-Negotiable)

Wayfr makes four absolute promises to every user:

  PROMISE 1 — Camera footage NEVER leaves the device.
              Not one frame. Not a thumbnail. Not metadata about what was seen.
              All visual processing runs in the device's secure compute environment.

  PROMISE 2 — Your precise location is NEVER transmitted or stored.
              The server never knows where you are standing inside a venue.
              Only anonymised zone-level identifiers are ever sent for routing.

  PROMISE 3 — Your device sensors are NEVER read without your active consent.
              Each permission is requested exactly when it is needed and explained
              in plain language before the system prompt appears.

  PROMISE 4 — You can delete everything. Immediately. Completely.
              One tap deletes your account, all stored data, all cached data,
              all analytics events, and all backups within 30 days.

---

## 21.2 CAMERA PRIVACY

### 21.2A What the Camera IS Used For
- Live AR view rendering on-screen (never saved)
- Feature point extraction for visual SLAM (on-device only)
- QR code detection (decoded on-device, only the encoded text value leaves device)
- Photo sphere capture during operator imaging (explicit operator tap to capture)
- Shop photo capture during operator stall tagging (explicit operator tap to capture)

### 21.2B What the Camera is NEVER Used For
- Facial recognition of any kind — never, not even for feature point matching
- Person detection or counting (crowd analytics must use sensor fusion, never camera AI)
- Recording of any video — camera stream is never written to disk or memory buffer
  beyond the current processing frame (single-frame sliding window only)
- Transmission of any image data to any server
- Background camera access — camera is ONLY active when the AR screen is foreground
  and user has explicitly started navigation or operator imaging

### 21.2C Camera Permission Implementation (iOS)
```swift
// NSCameraUsageDescription in Info.plist — REQUIRED exact text:
"Wayfr uses your camera only on your device to show AR navigation arrows
 in your live view and to detect QR codes. No images or video are ever
 recorded, saved, or transmitted."

// Camera must stop immediately on:
// - App goes to background: UIApplication.didEnterBackgroundNotification
// - Navigation is cancelled: user taps back button
// - Screen turns off: UIApplication.willResignActiveNotification
// Implementation:
NotificationCenter.default.addObserver(
  forName: UIApplication.didEnterBackgroundNotification,
  object: nil, queue: .main
) { _ in
  arSession.pause()       // ARKit session paused = camera stops
  cameraSession.stopRunning() // Belt-and-suspenders stop
}
```

### 21.2D Camera Permission Implementation (Android)
```kotlin
// AndroidManifest.xml:
<uses-permission android:name="android.permission.CAMERA" />
// In strings.xml (shown in permission rationale):
"Wayfr uses your camera only on-screen for AR navigation and QR codes.
 No images are saved or sent anywhere."

// Camera must stop on lifecycle events:
override fun onPause() {
    super.onPause()
    arSession?.pause()
    cameraPreview?.stopPreview()
}
// Also stop on: onStop(), onDestroy()
// Camera session must be completely released (not just paused) on onDestroy()
```

### 21.2E Frame Processing Privacy Enforcement
```typescript
// React Native Vision Camera frame processor:
// The frame processor runs in a worklet — no async I/O possible by design
// This architecturally prevents frames from being transmitted

const frameProcessor = useFrameProcessor((frame) => {
  'worklet'
  // Extract feature descriptors — runs entirely in JS worklet context
  const descriptors = extractORBDescriptors(frame)
  // Only the descriptors (numeric arrays) leave the worklet
  // The frame itself is never accessible from the main thread after this
  runOnJS(sendDescriptors)(descriptors) // descriptors only, never raw frame
}, [])

// AUDIT REQUIREMENT:
// Before every release, automated test must verify:
// - No base64 image data appears in any network request
// - No image files created in app's document directory
// - No camera frames in memory after navigation session ends
```

### 21.2F Operator Imaging Camera Privacy
- Operator photo captures: stored ONLY in device photo library first
- User explicitly reviews and confirms before upload
- Upload goes to venue's S3 bucket (operator's own venue data)
- Photos contain only venue infrastructure: walls, signs, shop fronts
- Photos MUST NOT contain identifiable people — app detects and blurs faces
  before upload using on-device ML (Vision framework iOS / ML Kit Android)
- Face detection and blurring runs on-device before any upload
- If face detected and blur fails: upload blocked with error "Please retake without people in frame"

---

## 21.3 LOCATION PRIVACY

### 21.3A Precise Location — Never Transmitted
The server-side routing engine works entirely on ANONYMISED GRAPH NODES,
not on raw coordinates:

```
WRONG (never do this):
Client sends: { x: 143.7, y: 88.2, floor: 2, venueId: "phx-001" }
Server knows exactly where you are. This is a privacy violation.

CORRECT (what Wayfr does):
Client computes position locally: x=143.7, y=88.2, floor=2
Client maps position to nearest graph node: node="corridor-B-F2-node-47"
Client sends: { fromNode: "corridor-B-F2-node-47", toNode: "apple-store-entry" }
Server returns: { waypoints: ["node-47","node-52","node-61","apple-store-entry"] }
Server never learns x=143.7, y=88.2. It only knows you're "in corridor B, floor 2."
Corridor B may contain hundreds of users at any time — no individual is identifiable.
```

### 21.3B Zone-Level Anonymisation
- Navigation graph nodes are grouped into "zones" (e.g., Zone B covers ~200m²)
- Analytics events send zone ID, never node ID (zones have 20–50 nodes each)
- Zone IDs are rotated daily (zone "B-2025-05-05" ≠ zone "B-2025-05-06") — prevents linkage across days
- Analytics events contain: venueId, zoneId (daily-rotated), sessionToken (random per session, no user ID), eventType, timestamp (rounded to nearest minute)

### 21.3C Location Permission Implementation (iOS)
```swift
// Info.plist REQUIRED keys and exact descriptions:

// NSLocationWhenInUseUsageDescription:
"Wayfr uses your approximate location to estimate which floor you are on
 and to show shops near you. Your exact position is processed only on your
 device and is never sent to our servers."

// NSLocationAlwaysAndWhenInUseUsageDescription (ONLY for child safety feature):
"When child safety mode is active, Wayfr needs background location to alert
 you if your child moves too far away. This runs only while child safety is
 enabled and you are inside a registered venue."

// NEVER request "Always" permission unless user has enabled child safety.
// Request "When In Use" first. Only escalate to "Always" after user
// explicitly enables child safety AND confirms understanding of background use.

// Request permission ONLY at the moment of first need:
let locationManager = CLLocationManager()
// Do NOT call requestAlwaysAuthorization() on app launch.
// Call requestWhenInUseAuthorization() only when user opens AR screen.
// Call requestAlwaysAuthorization() only after child safety toggle confirmed.
```

### 21.3D Location Permission Implementation (Android)
```kotlin
// AndroidManifest.xml:
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
// ONLY if child safety enabled:
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

// Rationale strings in strings.xml:
// Fine location rationale:
"Wayfr uses your location to estimate your floor and show nearby shops.
 Your exact position never leaves your device."

// Background location rationale (child safety ONLY):
"Child Safety needs background location to alert you if your child
 moves away while you are using other apps. This only works inside
 registered venues."

// Android 12+ background location: must be requested separately AFTER
// foreground location is granted. Cannot be requested in same dialog.
// Failure to follow this = Play Store rejection.

// Coarse location only for Wi-Fi fingerprinting zone matching:
// Wi-Fi scan results require either FINE or COARSE location on Android 10+
// Use COARSE when FINE is unavailable (reduces precision but preserves privacy)
```

### 21.3E What Location Data Is Stored (Strict Limits)
```
STORED ON DEVICE (user can delete):
  - Last known venue + zone (for cold-start — cleared after 24h of inactivity)
  - Saved favourite destinations (user-initiated, user can delete individually)
  - Visit history (optional, off by default, user opt-in explicitly)

STORED ON SERVER (anonymised only):
  - Zone-level dwell time (no user ID, session token only, rounded timestamps)
  - Zone entry/exit events for analytics (daily-rotated zone IDs)
  - NOTHING ELSE

NEVER STORED ANYWHERE:
  - Raw X, Y, Z coordinates
  - Precise GPS coordinates
  - Movement tracks or trajectories
  - Time-stamped position sequences that could reconstruct movement
  - Association between a user identity and a specific position
```

---

## 21.4 SENSOR PRIVACY (Accelerometer, Gyroscope, Barometer)

### 21.4A Sensor Data Usage
| Sensor | Used For | Stored? | Transmitted? |
|---|---|---|---|
| Accelerometer | Step counting for dead reckoning | Never | Never |
| Gyroscope | Heading estimation between camera frames | Never | Never |
| Barometer | Floor-level detection | Never | Never (floor NUMBER only, not raw pressure) |
| Magnetometer | Compass heading for arrow mode | Never | Never |
| Proximity | Turn off screen if phone in pocket (battery save) | Never | Never |
| Microphone | Voice search ONLY (when user taps mic) | Never (stream discarded after recognition) | Audio goes to on-device speech recognition only |

### 21.4B Sensor Access Declaration (iOS)
```swift
// Sensors that do NOT require permission on iOS (background use rules still apply):
// Accelerometer, gyroscope, barometer, magnetometer — no permission needed
// BUT: must follow background execution rules

// Sensors must be stopped when app goes to background (except child safety):
override func applicationDidEnterBackground(_ application: UIApplication) {
    motionManager.stopAccelerometerUpdates()
    motionManager.stopGyroUpdates()
    altimeter.stopRelativeAltitudeUpdates()
    // Only continue barometer if child safety floor-tracking is active
    // AND user has explicitly consented to background sensor use
}
```

### 21.4C Microphone (Voice Search)
```swift
// NSMicrophoneUsageDescription in Info.plist:
"Wayfr uses your microphone only when you tap the voice search button.
 Audio is processed on your device and is never recorded or stored."

// Use on-device speech recognition ONLY:
// iOS: SFSpeechRecognizer with requiresOnDeviceRecognition = true
let recognizer = SFSpeechRecognizer()!
let request = SFSpeechAudioBufferRecognitionRequest()
request.requiresOnDeviceRecognition = true  // MANDATORY — no cloud

// Android: SpeechRecognizer with EXTRA_PREFER_OFFLINE = true
intent.putExtra(RecognizerIntent.EXTRA_PREFER_OFFLINE, true)

// Microphone must be released immediately after recognition completes
// Record button must show LIVE indicator while microphone is active
// One-second silence = auto-stop + release microphone
```

---

## 21.5 NETWORK PRIVACY

### 21.5A Certificate Pinning (Prevents Man-in-Middle Attacks)
```typescript
// React Native: use react-native-ssl-pinning or OkHttp pinning (Android)
// Pin the leaf certificate AND the intermediate CA

// iOS — Info.plist NSAppTransportSecurity:
// NSPinnedDomains: { "api.wayfr.app": { NSIncludesSubdomains: true,
//   NSPinnedLeafIdentities: [{ SPKI-SHA256-BASE64: "<hash>" }] } }

// Android — network_security_config.xml:
<network-security-config>
  <domain-config>
    <domain includeSubdomains="true">api.wayfr.app</domain>
    <pin-set expiration="2026-01-01">
      <pin digest="SHA-256">PRIMARY_HASH</pin>
      <pin digest="SHA-256">BACKUP_HASH</pin>  <!-- Always have a backup pin -->
    </pin-set>
  </domain-config>
</network-security-config>

// PROCESS: Update pins 30 days before certificate renewal.
// Keep backup pin = next certificate's SPKI hash.
// Automated alert: 45 days before certificate expiry → engineer must rotate.
```

### 21.5B Request Minimisation
Every API request carries the minimum necessary data:

```typescript
// WRONG: sends full user state on every request
axios.post('/navigate/route', {
  userId: currentUser.id,
  email: currentUser.email,
  name: currentUser.name,
  position: { x: 143.7, y: 88.2, floor: 2 },
  venueId: 'phx-001',
  destination: 'apple-store'
})

// CORRECT: sends only what the server needs to compute a route
axios.post('/navigate/route', {
  sessionToken: sessionToken,   // Random per session, no user identity
  fromNode: 'corridor-B-F2-node-47',  // Zone-level, not precise coords
  toNode: 'apple-store-entry',
  accessible: userPrefs.accessible   // Routing preference only
}, {
  headers: { Authorization: `Bearer ${accessToken}` }
  // Access token identifies user server-side — but route request has no name/email
})
```

### 21.5C Analytics Event Anonymisation
```typescript
// Every analytics event is stripped of personal identifiers before sending:

interface PrivacyAnonymisedEvent {
  sessionToken: string        // Random UUID per session, regenerated on app open
                              // Never linked to userId on server
  venueId: string             // Venue is public information
  zoneId: string              // Daily-rotated zone ID
  eventType: EventType        // 'navigation_start' | 'stall_view' | 'search' etc.
  timestamp: number           // Rounded to nearest minute (not exact second)
  navigationMode?: 'ar'|'map'|'arrow'  // Aggregate stat, not personal
  // NEVER INCLUDE: userId, email, name, precise position, device ID, IP address
}

// Batch events — send every 60 seconds (not per-action, reduces correlation risk)
// Events fired but app offline: queued locally, sent when online
// If offline for >24h: events discarded (do not batch days of movement data)
```

### 21.5D IP Address Handling
- Cloudflare proxies all requests — origin server never sees user IP
- Cloudflare IP logs retained for 24 hours only (Cloudflare's privacy mode)
- No IP address written to application logs
- No IP address stored in database (not even in auth logs — only country code)
- VPN users: no special treatment, no VPN detection, no blocking

---

## 21.6 DATA STORAGE PRIVACY (ON DEVICE)

### 21.6A What Is Stored on Device and Where
```
KEYCHAIN (iOS) / ANDROID KEYSTORE — Most sensitive, hardware-backed:
  - Access token (JWT)
  - Refresh token
  - Biometric credential keys
  - Child Safety encryption keys

MMKV ENCRYPTED STORE (AES-256, key from device secure element):
  - User preferences (navigation mode, language, accessibility)
  - Cached venue map package (point cloud data)
  - Cached stall/POI data for current venue
  - Last known zone (cleared after 24h)
  - Ad impression history (for frequency capping — stored locally, not server)

DOCUMENTS DIRECTORY (NOT backed up to iCloud/Google Drive):
  - Operator: captured photos pending review before upload
  - Cleared immediately after upload or session cancel

NOT STORED ANYWHERE:
  - Camera frames
  - Raw sensor readings
  - Position history / movement trajectory
  - Other users' data
```

### 21.6B iCloud / Google Drive Backup Exclusion
```swift
// iOS — exclude sensitive files from iCloud backup:
var url = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
url.setTemporaryResourceValue(true, forKey: .isExcludedFromBackupKey)
// Apply to: entire app document directory (we don't want ANY file backed up by default)
// MMKV store path must also be excluded
```

```kotlin
// Android — exclude from Auto Backup:
// AndroidManifest.xml:
<application android:fullBackupContent="@xml/backup_rules" ...>
// res/xml/backup_rules.xml:
<full-backup-content>
  <exclude domain="sharedpref" path="." />
  <exclude domain="database" path="." />
  <exclude domain="file" path="." />
  <!-- Only allow backup of: user display name, language preference -->
  <include domain="sharedpref" path="user_display_prefs.xml" />
</full-backup-content>
```

### 21.6C Cache Expiry & Cleanup
```typescript
// All cached data has mandatory expiry:
const CACHE_RULES = {
  venueMapPackage: 30 * 24 * 60 * 60 * 1000,   // 30 days (operator re-scans monthly)
  stallData: 1 * 60 * 60 * 1000,                // 1 hour
  lastKnownZone: 24 * 60 * 60 * 1000,           // 24 hours
  adImpressionHistory: 24 * 60 * 60 * 1000,     // 24 hours (resets daily)
  searchHistory: 7 * 24 * 60 * 60 * 1000,       // 7 days (user can clear anytime)
  sessionToken: 0,                               // Never persisted (in-memory only)
}

// On app launch: sweep cache for expired entries
// On account logout: wipe entire MMKV store immediately
// On account deletion: wipe MMKV store + keychain entries + operator photos
```

---

## 21.7 CHILD DATA PRIVACY (STRICTEST TIER)

Child data is subject to: COPPA (US), GDPR Article 8 (EU), DPDP Act Section 9 (India),
Children's Online Privacy Protection Act analogues in each operating country.

### 21.7A Age Gating
```typescript
// At registration: date of birth collected
// Under 13: account creation blocked (not just a warning — hard block)
// Under 18: cannot register as operator or admin
// Under 13 attempting QR guest mode: no data collection, no analytics events

const validateAge = (dob: Date): AgeGroup => {
  const age = differenceInYears(new Date(), dob)
  if (age < 13) return 'UNDER_13_BLOCKED'
  if (age < 18) return 'TEEN_LIMITED'
  return 'ADULT_FULL'
}

// UNDER_13_BLOCKED: cannot create account, cannot use child mode alone,
//                   CAN use QR guest mode (zero data collection)
// TEEN_LIMITED: can create account, cannot be operator/admin, parental consent
//               required for child safety profile registration
```

### 21.7B Child Profile Data Minimisation
```typescript
// What is stored for a child profile:
interface ChildProfile {
  id: string                    // Random UUID
  parentUserId: string          // Links to parent account
  displayName: string           // First name only — no surname stored
  ageGroup: 'young' | 'older'  // "young" = under 8, "older" = 8–17
                                // Exact age not stored after registration
  linkedDeviceId: string        // Hashed device GUID (not raw device ID)
  emergencyContactCount: number // Count only stored in app, contact details in vault
  safeZoneMetres: number
  // NOT STORED: photo (optional, stored encrypted, visible only to parent)
  // NOT STORED: school, address, surname, social profiles
}

// Emergency contacts: stored in encrypted vault (parent's encryption key)
// Server stores only: contactCount, hashed phone numbers (for deduplication)
// Server CANNOT read the actual contact names or phone numbers
```

### 21.7C Child Position — Maximum Protection
```typescript
// Child position is doubly protected:

// Step 1: Child device encrypts its position with a session key
// Session key is derived from: parent's account ID + daily salt (changes daily)
// Only the parent's device (holding account ID) can decrypt

// Step 2: Server receives encrypted position blob — cannot read it
// Server only forwards blob to parent's WebSocket connection

// Step 3: Parent device decrypts blob locally and displays on map

// Step 4: Server-side alert computation:
// Server receives: encrypted_child_blob + encrypted_parent_blob
// Server computes: approximate distance using encrypted bounding boxes
// (Secure computation: knows distance without knowing positions)
// If distance > threshold: fires alert
// Server NEVER stores either blob — purely in-memory, discarded after computation

// After alert resolves: all session keys rotated immediately
// Position data retention: ZERO. Nothing logged, nothing stored.
```

### 21.7D Parental Consent Record
```typescript
// When parent registers child profile:
// Store consent record:
interface ConsentRecord {
  parentUserId: string
  consentTimestamp: Date
  consentIpCountry: string    // Country only, not IP address
  consentMethod: 'in_app'
  consentVersion: '1.2'       // Version of consent text shown
  childAgeGroupConfirmed: boolean
  backgroundLocationConsented: boolean  // Separate explicit consent
  dataRetentionAcknowledged: boolean
}
// Consent record retained for 7 years (legal requirement in most jurisdictions)
// Even after account deletion: consent record retained (anonymised — no name)
```

---

## 21.8 PERMISSIONS — COMPLETE IMPLEMENTATION GUIDE

### 21.8A The Never-Ask-Upfront Rule
NEVER request any permission on app launch.
Each permission is requested at the exact moment it is first needed.
NEVER request multiple permissions in a single dialog sequence.
If user denies a permission: app continues with gracefully degraded functionality.
Denied permission is NEVER asked again in the same session.
If needed: show in-app settings prompt (with explanation) — never a system re-prompt.

### 21.8B Permission Request Timing & Justification
```
Camera:
  Request: When user taps "Start AR" or "Scan QR" for the first time
  Pre-prompt text shown BEFORE system dialog:
    "To show navigation arrows in your live camera view, Wayfr needs camera
     access. Your camera feed never leaves your device."
  If denied: app switches to Map mode automatically, explains why in-app

Location (When In Use):
  Request: When user opens home screen for the first time
  Pre-prompt text:
    "To show shops near you and estimate your floor, Wayfr needs your
     approximate location. Your exact position is never sent to our servers."
  If denied: search still works, nearby sort disabled, floor must be set manually

Location (Always — Background):
  Request: ONLY when user enables child safety mode, after When In Use already granted
  Pre-prompt text (shown before system dialog):
    "Child Safety needs to check your child's distance even when Wayfr is in
     the background. This runs only when you are inside a registered venue with
     child safety active. You can turn this off at any time in Settings."
  iOS extra step: after "Allow Once" / "Allow While Using" — separately
    take user to Settings to enable "Always". Explain why with screenshots.
  If denied: child safety distance alerts only work while app is foreground

Microphone:
  Request: When user taps voice search mic button for the first time
  Pre-prompt text:
    "Tap and speak to search. Audio is understood on your device and never
     recorded or sent anywhere."
  If denied: mic button hidden, text search shown instead

Motion (iOS) / Activity Recognition (Android):
  Request: On first navigation session start (needed for dead reckoning)
  Pre-prompt text:
    "Wayfr uses your phone's motion sensors to keep your position accurate
     between camera updates. This data stays entirely on your device."
  If denied: dead reckoning disabled; slightly lower accuracy between frames

Notifications:
  Request: Only after child safety is enabled (where notifications are critical)
  Pre-prompt text:
    "Child Safety alerts need notifications to reach you even when Wayfr
     is in the background. We'll only notify you about child safety events."
  If denied: alerts only show if app is foreground (child safety degrades)
```

### 21.8C iOS App Privacy Report Compliance
Every sensor and network domain used by the app MUST be declared in:
`PrivacyInfo.xcprivacy` (required by Apple since iOS 17 / Xcode 15):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
  <key>NSPrivacyTracking</key>
  <false/>  <!-- We do NOT track users across apps or sites -->

  <key>NSPrivacyTrackingDomains</key>
  <array/>  <!-- Empty — no tracking domains -->

  <key>NSPrivacyCollectedDataTypes</key>
  <array>
    <dict>
      <key>NSPrivacyCollectedDataType</key>
      <string>NSPrivacyCollectedDataTypePreciseLocation</string>
      <key>NSPrivacyCollectedDataTypeLinked</key>
      <false/>       <!-- Not linked to user identity -->
      <key>NSPrivacyCollectedDataTypeTracking</key>
      <false/>       <!-- Not used for tracking -->
      <key>NSPrivacyCollectedDataTypePurposes</key>
      <array>
        <string>NSPrivacyCollectedDataTypePurposeAppFunctionality</string>
      </array>
    </dict>
    <!-- Repeat for: CoarseLocation, Name, EmailAddress -->
    <!-- DO NOT declare: BrowsingHistory, PurchaseHistory, SearchHistory -->
    <!-- (We do not collect these) -->
  </array>

  <key>NSPrivacyAccessedAPITypes</key>
  <array>
    <dict>
      <key>NSPrivacyAccessedAPIType</key>
      <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
      <key>NSPrivacyAccessedAPITypeReasons</key>
      <array><string>CA92.1</string></array>  <!-- App preferences storage -->
    </dict>
    <dict>
      <key>NSPrivacyAccessedAPIType</key>
      <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
      <key>NSPrivacyAccessedAPITypeReasons</key>
      <array><string>C617.1</string></array>  <!-- Cache expiry checks -->
    </dict>
  </array>
</dict>
</plist>
```

### 21.8D Android Privacy Declaration (Google Play Data Safety)
The Data Safety form in Google Play Console must accurately declare:

```
Data collected and shared:
  Name:           Collected, Not shared, Encrypted in transit, User can delete
  Email:          Collected, Not shared, Encrypted in transit, User can delete
  Approximate location: Collected, Not shared, Encrypted in transit, User can delete
  Precise location: NOT COLLECTED (processed on-device only)
  Photos:         Collected (operator only), Not shared with 3rd parties
  Audio:          NOT COLLECTED (processed on-device, not stored)
  App activity:   Collected (anonymised zone events), Not shared

Data NOT collected (must be explicitly marked as not collected):
  - Crash logs with personal data: No (Sentry crash data anonymised)
  - Financial info: No
  - Health info: No
  - Messages: No
  - Contacts: No (emergency contacts stored encrypted, never on server)
  - Web browsing: No
  - Device ID: No (we use rotated session tokens)
```

---

## 21.9 THIRD-PARTY SDK PRIVACY AUDIT

Every third-party library included in the app must pass this audit BEFORE inclusion.
If a library fails: find an alternative or build it in-house.

### 21.9A Audit Checklist Per Library
```
For each SDK/library, document:
  [ ] Does it access camera? → If yes, is it in-process only? (required)
  [ ] Does it access location? → If yes, does it transmit location? (forbidden)
  [ ] Does it set tracking cookies or identifiers? (forbidden)
  [ ] Does it have its own analytics or telemetry? → Must be disabled
  [ ] Does it send data to its own servers? → If yes: what, when, how to disable
  [ ] Is it GDPR-compliant? → Must have DPA available
  [ ] Is it open source? → Preferred (auditable)
  [ ] Does it require its own privacy policy disclosure?
```

### 21.9B Approved Libraries & Their Privacy Status
```
react-native-vision-camera:
  Camera access: Yes (our controlled use only)
  Transmits data: No (open source, verified)
  Telemetry: None
  Status: APPROVED

ViroReact (AR):
  Camera access: Yes (ARKit/ARCore passthrough)
  Transmits data: No
  Telemetry: None
  Status: APPROVED

react-native-biometrics:
  Biometric: Yes (WebAuthn, keys stay in Secure Enclave/StrongBox)
  Transmits data: No
  Status: APPROVED

Sentry (crash reporting):
  Data sent: Stack traces, device type, OS version
  Personal data: MUST configure beforeSend to strip: user.email, user.name,
    request.url if contains user ID, any breadcrumbs with personal data
  Config required:
    Sentry.init({
      beforeSend: (event) => {
        if (event.user) event.user = { id: 'anonymised' }
        return event
      }
    })
  Status: APPROVED with mandatory configuration above

Datadog (APM — backend only, not in mobile app):
  Status: APPROVED (server-side only, never in client app)

Google Fonts (via CDN — web PWA only):
  Risk: Font requests leak page visits to Google
  Mitigation: Self-host all fonts (download and serve from our CDN)
  Status: APPROVED only if self-hosted

PROHIBITED LIBRARIES (never include):
  - Facebook SDK (any) — tracks across apps
  - Firebase Analytics — transmits device ID + usage to Google
  - Firebase Crashlytics — can include personal data in crash reports
  - Amplitude — user behaviour analytics transmitted to third party
  - Mixpanel — user identity tracking
  - Branch.io — cross-app tracking
  - AppsFlyer — advertising attribution tracking
  - Any advertising SDK — permanently prohibited
```

---

## 21.10 PRIVACY IN THE AR IMAGING PIPELINE (OPERATOR)

### 21.10A People in Operator Scans
During venue imaging, real people will appear in the camera frames.

```
RULE: No identifiable person may be stored in the venue map package.

Implementation:
1. On-device face detection during frame capture (MLKit / Vision framework)
2. Any face detected → that region of the frame is blacked out before
   feature point extraction (so facial features never become SLAM landmarks)
3. Full-body pedestrian detection → walking person regions excluded from
   point cloud generation (moving objects corrupt SLAM anyway)
4. Any captured photo for shop tagging → on-device face blur applied
   before upload (Gaussian blur radius 20px on detected face bounding boxes)
5. If face blur confidence < 85%: upload blocked, operator must retake

RESULT: The stored point cloud contains only static venue infrastructure.
        No person who walked through during operator imaging is in the data.
```

### 21.10B Venue Staff Privacy (Operators)
- Operator imaging session logs: start time, floor, completion % — no position trail
- Operator cannot be tracked through the venue during imaging session
- Imaging session metadata (frames captured, quality scores) stored for 30 days then deleted
- Operator photos uploaded: associated with venue+floor+POI, NOT with operator identity

---

## 21.11 PRIVACY SETTINGS IN APP (USER-ACCESSIBLE)

Every privacy control is reachable in TWO taps from the home screen.
Profile → Privacy Settings shows:

```
Privacy Settings Screen:
┌─────────────────────────────────────────────────────┐
│ LOCATION                                            │
│ ● Location while using app        [ALLOW / DENY →] │
│   Used to estimate your floor and show nearby shops │
│                                                     │
│ ● Background location (Child Safety) [OFF / ON →]  │
│   Only active when child safety is enabled          │
│                                                     │
│ ANALYTICS                                           │
│ ● Share anonymous usage data       [OFF    ●──]    │
│   Helps improve navigation accuracy. Never          │
│   includes your identity or precise location.       │
│                                                     │
│ PERSONALISATION                                     │
│ ● Location-based ads               [OFF    ●──]    │
│   Show ads relevant to your current floor           │
│                                                     │
│ HISTORY                                             │
│ ● Save visit history               [OFF    ●──]    │
│   Stores venues visited on this device only         │
│ ● Clear search history             [Clear →]       │
│ ● Clear visit history              [Clear →]       │
│                                                     │
│ YOUR DATA                                           │
│ ● Download my data                 [Request →]     │
│   Receive export within 30 days (GDPR Article 20)  │
│ ● Delete my account                [Delete →]      │
│   Permanently removes all your data within 30 days │
│                                                     │
│ LEGAL                                               │
│ ● Privacy Policy                   [Read →]        │
│ ● Cookie Settings                  [Manage →]      │
│ ● Data Processing Agreement        [Download →]    │
│   (For venue operators)                             │
└─────────────────────────────────────────────────────┘

Defaults: ALL optional settings are OFF by default.
Users must actively opt IN to analytics, personalisation, and history.
This is the correct GDPR "opt-in" model (not the illegal pre-ticked "opt-out").
```

---

## 21.12 GDPR / DPDP (INDIA) / CCPA — COMPLIANCE MATRIX

| Requirement | Regulation | Implementation |
|---|---|---|
| Lawful basis for processing | GDPR Art.6 | Contract (navigation service) + Consent (analytics, ads) |
| Explicit consent before data collection | GDPR Art.7, DPDP S.6 | Consent screen on registration, granular toggles in settings |
| Right to access personal data | GDPR Art.15, CCPA | "Download my data" in settings, delivered within 30 days |
| Right to erasure | GDPR Art.17, DPDP S.13 | "Delete account" in settings, executed within 30 days |
| Right to data portability | GDPR Art.20 | Data export in JSON format (machine-readable) |
| Right to restrict processing | GDPR Art.18 | Granular opt-outs in privacy settings |
| Data minimisation | GDPR Art.5(1)(c) | Only zone-level, anonymised analytics — see Section 21.3 |
| Purpose limitation | GDPR Art.5(1)(b) | Location data used only for navigation, never profiling |
| Storage limitation | GDPR Art.5(1)(e) | Retention schedules in Section 21.6C |
| Children's data protection | GDPR Art.8, COPPA, DPDP S.9 | Age gate, parental consent, no ads to under-18 |
| Privacy by design | GDPR Art.25 | On-device processing architecture (not a policy, the design) |
| Data breach notification | GDPR Art.33, DPDP S.8 | Automated detection → DPO in 1h → users in 72h |
| Cross-border transfer | GDPR Art.46, DPDP S.16 | Standard Contractual Clauses for EU→US data; India data stays in ap-south-1 |
| DPA for operators | GDPR Art.28 | Data Processing Agreement offered to all venue operators |
| Do Not Sell (opt-out) | CCPA §1798.120 | "Do Not Sell My Personal Information" link in settings (for California users) |
| Opt-out of targeted ads | CCPA, DPDP | Ad personalisation toggle defaults OFF |

---

## 21.13 PRIVACY TESTING — MANDATORY QA GATES

Before every release to App Store / Play Store, MUST pass:

### 21.13A Network Inspection Tests
```bash
# Run Charles Proxy / mitmproxy as man-in-middle on test device
# Disable certificate pinning on test build ONLY
# Navigate through entire app for 30 minutes

# MUST NOT OBSERVE:
# - Any image data (base64 encoded or otherwise) in any request
# - Any raw coordinates (x, y as floats in any request body)
# - User name or email in any analytics event
# - Device IDFA / GAID in any request
# - Any request to third-party analytics domains (Firebase, Amplitude, etc.)
# - Camera feed data in any form

# MUST OBSERVE:
# - All requests to api.wayfr.app only (no unexpected domains)
# - Session tokens (random UUIDs, no user identity embedded)
# - Zone IDs (not precise coordinates)
# - Rounded timestamps (to nearest minute)
```

### 21.13B On-Device Storage Audit
```bash
# After a full navigation session, inspect device storage:
# iOS: Xcode → Devices → App Container download
# Android: adb pull /data/data/app.wayfr/

# MUST NOT FIND:
# - Any image files in Documents/ (except operator photos pending upload)
# - Any location coordinate files
# - Any SQLite tables with lat/lng columns populated
# - Any log files containing email addresses or names

# MUST FIND:
# - MMKV store (encrypted, binary)
# - Keychain items (inaccessible without device unlock)
# - Cached venue map package (binary point cloud — no personal data)
```

### 21.13C Camera Privacy Test
```bash
# With network monitoring active + device storage monitoring:
# 1. Open AR navigation
# 2. Walk around for 5 minutes
# 3. Close app

# VERIFY:
# - Zero bytes of image data sent over network during session
# - Zero image files created in any app directory
# - Camera session reported as "stopped" in iOS Privacy Report
#   (Settings → Privacy & Security → App Privacy Report → Wayfr)
```

### 21.13D iOS Privacy Report Check
```
After every TestFlight build, testers run:
Settings → Privacy & Security → App Privacy Report

Wayfr entry MUST show:
  Camera: Active only when AR screen was open (never in background)
  Location: Active only when navigation screen was open
  Microphone: Active only when mic button was tapped
  Contacts: Never accessed
  Calendar: Never accessed
  Photos: Only accessed if operator tapped "choose photo"
  Sensor data: Accelerometer/Gyro only during active navigation

FAIL CRITERIA:
  Any sensor accessed outside the expected windows = privacy bug = SHIP BLOCKER
```

---

## 21.14 PRIVACY INCIDENT RESPONSE PLAN

### Definition of a Privacy Incident
Any unintended disclosure, loss, or unauthorised access of:
- User personal data (name, email, phone)
- User location data (zone-level or precise)
- Child profile data (any)
- Operator credentials

### Response Timeline
```
HOUR 0:    Incident detected (automated alert or user report)
HOUR 0-1:  DPO and CTO notified, incident severity assessed (P1/P2/P3)
HOUR 1-4:  Containment (revoke tokens, patch vulnerability, disable affected feature)
HOUR 4-24: Root cause analysis, scope determination (how many users affected)
HOUR 24-72: Regulatory notification (GDPR: supervisory authority within 72h)
HOUR 72+:  User notification (if personal data affected), detailed incident report
DAY 14:    Post-incident review: full timeline, root cause, remediation plan, controls added
```

### P1 Incidents (Highest Priority — Immediate Response)
- Any child position data exposed
- Any user credentials (password hashes) leaked
- Camera data transmission detected
- Any personal data of >1000 users exposed

### Severity Assessment Matrix
| Data Type Exposed | Users Affected | Severity |
|---|---|---|
| Child position data | Any | P1 — Immediate |
| Credentials / tokens | Any | P1 — Immediate |
| Precise location | >100 | P1 — Immediate |
| Precise location | <100 | P2 — Same day |
| Zone-level position | >10,000 | P2 — Same day |
| Email addresses | >100 | P2 — Same day |
| Anonymised analytics | Any | P3 — Within week |

---

## 21.15 PRIVACY SUMMARY FOR APP STORE LISTINGS

### iOS App Store Privacy Label (exact answers)
```
Data Not Collected: Health & Fitness, Financial Info, Browsing History,
                    Purchases, Sensitive Info, Contacts, Diagnostics

Data Collected — Linked to Identity:
  - Contact Info (email, name): Account functionality
  - Location (coarse/approximate): App functionality (navigation)

Data Collected — Not Linked to Identity:
  - Usage Data (anonymous zone events): App analytics
  - Location (coarse): Analytics (opt-in only)

Tracking: NO — this app does not track users across other apps or websites
```

### Google Play Data Safety (exact answers)
```
Does your app share user data with third parties? NO
Does your app collect user data? YES
  → Contact info (name, email): Required, can't turn off, user can delete
  → Location (approximate): Optional, can turn off, user can delete
Is the data encrypted in transit? YES
Does the user have the option to delete their data? YES
```

---

*END OF SECTION 21: DEVICE PRIVACY — COMPLETE ENFORCEMENT SPECIFICATION*
*This section was added to the Wayfr Master Prompt — Version 1.1*
*Every rule in this section is a SHIP BLOCKER if violated.*
*Privacy is not a feature. It is the foundation.*

