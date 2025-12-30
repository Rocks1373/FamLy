# FamLy – Flutter Architecture Blueprint

Private, family-only network built with Flutter for Android, iOS, Web, and tablets. Clean architecture, feature-modular, privacy-first, and emotion-forward UI.

## Core Principles
- Single Flutter codebase for all platforms with consistent UX and offline-first support.
- Clean Architecture: presentation (UI), domain (use cases/entities), data (repositories/datasources) separated.
- Feature-based modules; each independently testable.
- Predictable state management (Riverpod or Bloc) with no ad-hoc local state for shared relations.
- Role-aware navigation and access control; Root (Family Head) authority flows isolated.
- Sensitive logic and relationship computation run on secure services; client caches read-only projections only.

## Module Map
- Authentication: root verification, member invite, secure session handling.
- Profile & Identity: age, relation signals, salutation preferences, avatars; viewer-based relation display.
- Family Tree & Relation Engine: blood/in-law lines, post-marriage merge, viewer-scoped labels (no static uncle/aunt/cousin storage).
- Layer & Relationship Strength: dynamic layers (100–20), interaction logs, automatic upgrades.
- Messaging & Emojis: encrypted chats, allowed emojis only (❤️ 🤗 😂 🤲 🫂 💬 🌟 🙏), no third-party analytics, copy/export disabled on web for private messages.
- Events & Greetings: country/religion templates, event-driven communications (birth, death, health, celebration).
- Elder Respect & Salutation: age-based respect gates, Proud/Respect buttons for elders, mandatory salutations.
- Moderation & Reporting: zero-tolerance pipeline, content filters, escalation to root/appointed moderators.
- Settings & Privacy: session/device controls, data export requests, visibility preferences, robots.txt and no indexing for web.

## Feature Folder Structure (example)
```
lib/
  app/
    router/               # Role-aware routes/guards
    theme/                # Calm, family-friendly theming
  core/
    network/              # API clients, interceptors, E2E crypto hooks
    storage/              # Secure storage, cache policy
    widgets/              # Shared emotional buttons, respectful UI atoms
  features/
    auth/                 # data/domain/presentation
    profile/
    family_tree/
    relationship_layer/
    messaging/
    events/
    elder_respect/
    moderation/
    settings/
  l10n/                   # Greetings templates, locales
  main.dart
```

Each feature splits into `data/` (datasources, DTOs), `domain/` (entities, repositories, use cases), `presentation/` (views, state, controllers). Unit tests per layer; widget/integration tests per feature.

## State & Navigation
- Prefer Riverpod or Bloc for strict, testable state; immutable states and typed events.
- Navigation guards enforce role (root, elder, member, child) and layer permissions; unauthorized routes redirect with context-aware messaging.
- Deep links limited to authenticated, signed contexts; no public discovery.

## Data & Security Rules
- Relationship computation (viewer-based) executed on secure services; client only receives computed view models.
- End-to-end encryption for private chats; message content excluded from third-party analytics.
- Cached views are read-only; mutations require fresh signed operations.
- Web: disable message copy/export, set `robots.txt` to disallow indexing, secure cookies/sessions.

## Emotional UI Guidelines
- Calm, clean palette; avoid aggressive colors and addictive animations.
- Emotional buttons (widgets) log interaction signals for strength calculation:
  - ❤️ Love
  - 🤗 Care
  - 😂 Laugh
  - 🤲 Don’t worry
  - 🫂 I will help
  - 💬 Come to me
  - 🌟 Proud (elder-focused)
  - 🙏 Respect (elder-focused)
- Elder interaction widgets auto-enable when viewer is younger; disabled when viewing older incorrectly.

## Premium UI/UX Principles for FamLy (Not a Social Clone)
- Feel: calm, respectful, warm, proud, emotionally intelligent; premium HD clarity (Apple-like restraint).
- Anti-patterns: no infinite scroll, no public likes/follower counts, no addictive streaks, no noisy feeds.
- Layouts: finite “Moments” grid/list with session caps; focus on family updates, rituals, greetings, and elder salutation prompts.
- Patterns to avoid: story rings, vanity metrics, public comments; replace with private reactions (emotional buttons) and short affirmations.
- Accessibility: large tap targets for elders, high contrast, readable type, motion with easing (no bouncy loops), offline-friendly states.
- Color: soft neutrals with one calm accent; avoid aggressive saturation; gradients subtle and slow.
- Typography: modern, legible sans with generous spacing; avoid default system look when possible.
- Interactions: guided flows (e.g., “Send Respect”, “Share Health Update”), clear confirmations, reversible actions where safe.
- Multi-role respect: surfaces show elder-first cues, age-aware salutations, and private context (who can see, why).

## Flutter Multi-Platform UI (Android, iOS, Web, Tablets)
- Single codebase with platform-appropriate layouts; never stretch mobile screens on web/tablet.
- Responsive patterns: `LayoutBuilder`/`MediaQuery` + breakpoints (e.g., compact <600dp, medium 600–1024dp, expanded >1024dp); switch list → grid and bottom-nav → side rail as width grows.
- Navigation: GoRouter with adaptive shells (bottom nav on phones, navigation rail on tablets, sidebar + top app bar on web/desktop).
- State: Riverpod for predictable, testable state across all form factors; avoid local widget state for shared relations.
- UI assets: vector icons (Flutter icons/SVG), high-res typography; provide optical-sized text styles per breakpoint.
- Theming: light/dark calm palettes; soft neutrals with a single accent; keep contrast for elders; animations subtle and non-addictive.
- Touch/Pointer: larger hit targets for elders; hover states on web/desktop; focus states for keyboard and accessibility.
- Performance/offline: cache read-only projections; defer heavy relation fetches; handle offline banners and retry loops gracefully.

## Mobile UI (Phone) – Calm, Intentional, No Social Clone
- Anti-patterns: no public feed, no stories, no reels, no follower counts, no like counters.
- Layout: card-based, soft shadows, generous white space, minimal motion; one-hand friendly hit targets and spacing.
- Home screen sections (finite, not infinite):
  1) Family Pulse — today’s important family updates (root/elders pinned first).  
  2) Events & Life Moments — birth/health/death/celebration cards with clear status and actions.  
  3) Messages from Beloved Ones — Layer 1 priority threads, quick entry to reply.  
  4) Gentle Reminders — birthdays, prayers, check-ins; actionable buttons (Respect, Care, Call).  
- Card anatomy: title, short context, who can see, time, primary action; no vanity metrics; private emotional reactions only.
- Navigation: bottom nav (e.g., Home, Family, Events, Messages, Profile). Consider long-press for quick actions (e.g., “Send Respect”).
- Interactions: intentional flows (confirmations on sensitive sends), undo where safe; no streaks or dopamine loops.
- Accessibility: large tap areas, readable typography, soft calm accent; keep motion minimal; respect dark/light themes.

## Web UI – Family Dashboard (Not a Mobile Clone)
- Feel: structured, calm, informational, premium; family space, not social media.
- Layout (3-column):
  - Left: Family Tree + navigation (role-aware), quick jump to branches, member search.
  - Center: Events, Announcements, Family Updates grouped by importance (not time); finite cards, no infinite scroll.
  - Right: Beloved Ones (Layer 1), Health Alerts, Elder Notices; high-visibility panels with clear actions.
- Typography: larger, elder-friendly sizes; generous line height; comfortable column widths.
- Input: mouse + keyboard friendly; focus/hover states; clear shortcuts for navigation/search.
- Content rules: importance-first ordering; no vanity metrics; private emotional reactions only.
- Theming: calm light/dark palettes; subtle gradients; soft shadows; restrained motion.
- Responsiveness: adapt to wide screens (grid) and medium screens (two columns with collapsible rail); never stretch mobile UI.

## Testing Strategy
- Unit tests per use case/repository.
- Widget tests for emotional buttons, respect gates, and guarded navigation.
- Integration tests for auth flows, root verification, role-aware routing, and encryption pipelines.
- Performance/offline tests for cached views and sync flows.

## Next Steps
- Initialize Flutter project with above structure.
- Pick Riverpod or Bloc and scaffold core providers/blocs for auth, navigation guards, and interaction logging.
- Define API contracts for relation computation, encryption, moderation, and event templates.

---

## Addendum: Technology Stack Update (Flutter Web + Mobile + Tablet)

### Section 15: Platform & Technology Decision
- Flutter for a single codebase across Android, iOS, Web, and tablets with consistent UX.
- Faster development/maintenance, offline-first family usage, strong animation support for emotional UI.
- Long-term scalability and reduced platform-specific differences.

### Section 16: Flutter Architecture Guidelines
- Clean Architecture; feature-based modular structure.
- Strict separation: UI / Domain logic / Data layer.
- State: Riverpod or Bloc; no uncontrolled local state for relations/layers.
- Navigation: role-aware, layer-aware access control, root authority screens separated.

### Section 17: Core Flutter Modules (Mandatory)
- Authentication
- Profile & Identity
- Family Tree & Relation Engine
- Layer & Relationship Strength
- Messaging & Emojis
- Events & Greetings
- Elder Respect & Salutation
- Moderation & Reporting
- Settings & Privacy

Each module must be independently testable.

### Section 18: UI & Emotional Design Rules (Flutter)
- Style: calm, clean, family-friendly; no aggressive colors or addictive animations.
- Emotional buttons (log interactions): ❤️ 🤗 😂 🤲 🫂 💬 🌟 🙏
- Elder interaction widgets auto-enable when viewer is younger; disabled when viewing older incorrectly.

### Section 19: Flutter Data & Security Rules
- No client-side relation calculation; sensitive logic in secured services.
- Cached read-only views allowed; end-to-end encryption for private chats.
- No third-party analytics for message content.

### Section 20: Web-Specific Rules (Flutter Web)
- Same privacy rules as mobile; disable copy/export of private messages.
- Prevent indexing (robots.txt); secure session handling.

### Section 21: Updated Codex / AI Prompt (Flutter)
Design and implement a private family-only application called **FamLy** using Flutter (Android, iOS, Web, Tablets) from a single codebase.

Core requirements:
- Strict family-only network with no public discovery.
- Root (Family Head) based verification system.
- Viewer-based relationship computation (never store uncle/aunt/cousin labels).
- Blood line and in-law line separation with post-marriage merge.
- Dynamic relationship layers (100–20) with automatic upgrades.
- Age-based respect system with mandatory elder salutation.
- Special “Respect” and “Proud” buttons for elders counted as interactions.
- Emoji system limited to love, care, laughter, reassurance, and support.
- Country and religion-based greeting templates.
- Event-driven communication (birth, death, health, celebration).
- Zero tolerance for vulgar or abusive content.
- Strong moderation and reporting workflow.
- Privacy-first design with no data selling or public exposure.

Use Flutter best practices, clean architecture, modular design, and future-ready scalability. The UI should feel calm, respectful, and family-oriented, inspired by social feeds but without public behavior.

---

## Why Flutter Is the Right Final Choice for FamLy
- One codebase → fewer relation-logic bugs.
- Same respect rules everywhere (web ≠ mobile mismatch avoided).
- Smooth emotional UI (elder respect buttons, calm animations).
- Offline-ready for family usage.
- Long-term maintainability.

## Next Logical Steps (choose one)
1) DATABASE → Flutter-ready schema + APIs  
2) FLUTTER_UI → Screen-by-screen widget plan  
3) RELATION_ENGINE → Exact algorithm spec  
4) MVP_FREEZE → Lock v1 features for development  

Tell me the next step and we proceed cleanly.

---

## Implementation Blueprint (Flutter + Riverpod + Guards)

- **Project init**
  - `flutter create famly`
  - `cd famly`
  - Flutter stable (latest), Dart >= 3.x

- **Dependencies (core)**
  - `flutter_riverpod`, `go_router`, `dio`, `freezed_annotation`, `json_annotation`, `flutter_secure_storage`, `intl`

- **Folder scaffold**
```
lib/
  main.dart
  app.dart
  core/
    config/        # env.dart, constants.dart
    routing/       # app_router.dart, route_guards.dart
    network/       # api_client.dart, api_interceptor.dart
    security/      # encryption_service.dart, secure_storage.dart
    moderation/    # content_filter.dart
  features/
    auth/          # data/domain/presentation
    profile/
    family_tree/
    interactions/
    events/
    moderation/
    settings/
  shared/
    widgets/
    models/
    utils/
  l10n/
```

- **Bootstrap**
```dart
void main() {
  runApp(const ProviderScope(child: FamLyApp()));
}
```

- **App shell**
```dart
class FamLyApp extends ConsumerWidget {
  const FamLyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(appRouterProvider);
    return MaterialApp.router(
      title: 'FamLy',
      routerConfig: router,
      theme: ThemeData(brightness: Brightness.light, useMaterial3: true),
    );
  }
}
```

- **Navigation guards (auth + role + layer)**
```dart
final appRouterProvider = Provider<GoRouter>((ref) {
  final authState = ref.watch(authStateProvider);
  return GoRouter(
    redirect: (_, state) {
      if (!authState.isAuthenticated) return '/login';
      return null;
    },
    routes: [
      GoRoute(path: '/login', builder: (_, __) => const LoginPage()),
      GoRoute(path: '/', builder: (_, __) => const HomePage()),
    ],
  );
});
```

- **Interaction logging (for layer upgrades)**
```dart
enum InteractionType { chat, comment, like, respect, proud, care, laugh, help }

class InteractionLogger {
  static Future<void> log({
    required String actorId,
    required String targetId,
    required InteractionType type,
    String? contextId,
  }) async {
    await ApiClient.post('/interactions/log', {
      'actorId': actorId,
      'targetId': targetId,
      'type': type.name,
      'contextId': contextId,
      'timestamp': DateTime.now().toIso8601String(),
    });
  }
}
```

- **API contracts (backend-agnostic)**
  - `POST /relationship/compute` → returns viewer-scoped relation view (`relationLabel`, `relationGroup`, `generationDelta`, `layer`, `isElder`).
  - `POST /interactions/log` → logs Respect/Proud/Care/Love/Laugh/Help; backend updates relationship strength, caps/decay, layer upgrades.
  - `POST /security/key` → returns public key; client never decrypts others’ data; E2E for chats only.
  - `POST /moderation/report` and `GET /moderation/status/{contentId}` → auto-hide immediately; statuses track review.
  - `GET /events/templates?country=IN&type=CONDOLENCE` → templated greetings; root-approved custom text only.

- **Elder salutation logic**
```dart
if (relation.isElder) {
  showRespectButtons(); // 🙏, 🌟 visible only to younger users, logged as high-value interactions
}
```

- **Security & compliance (client)**
  - No client-side relation inference; no raw score exposure; no public endpoints.
  - Secure storage for tokens only; message content excluded from analytics.
  - Web: disable copy/export for private messages; `robots.txt` disallow indexing.

- **Testing**
  - Unit tests: use cases/repositories.
  - Widget tests: emotional buttons, respect gates, guarded navigation.
  - Integration: auth flows, root verification, role-aware routing, encryption pipelines.
  - Performance/offline: cached views and sync flows.

---

## DATABASE: Flutter-Ready Schema + APIs (Backend-Agnostic Draft)

Focus: strict viewer-based relations, elder respect, moderation, and privacy-first messaging.

### Core Tables (minimum viable)
- `families` (id, name, root_user_id, created_at)
- `users` (id, full_name, dob, country, religion, avatar_url, created_at)
- `family_memberships` (id, family_id, user_id, role [root|elder|member|child], layer, joined_at, status)
- `invitations` (id, family_id, invited_email/phone, invited_by, token, expires_at, status)
- `kin_edges` (id, family_id, from_user_id, to_user_id, type [parent|child|spouse|sibling], created_at)  
  - Directional edges; spouse edges stored once with type `spouse`.
- `relation_cache` (viewer_id, target_id, family_id, relation_label, relation_group [BLOOD|INLAW], generation_delta, layer, is_elder, expires_at)  
  - Read-only cache; recompute server-side.
- `interaction_log` (id, actor_id, target_id, family_id, type [respect|proud|care|love|laugh|help|message], context_id, weight, created_at)
- `relationship_strength` (id, actor_id, target_id, family_id, score, layer, last_updated_at)  
  - Server updates score/layer using logged interactions.
- `threads` (id, family_id, type [dm|group], created_at)
- `thread_members` (thread_id, user_id, role [owner|member], joined_at)
- `messages` (id, thread_id, sender_id, cipher_text, sent_at, status, deleted_for)  
  - Cipher text only; no analytics columns.
- `events` (id, family_id, type [birth|death|health|celebration], country, religion, template_id, created_by, scheduled_for, created_at)
- `greeting_templates` (id, country, religion, event_type, text, locale)
- `moderation_reports` (id, content_type, content_id, reporter_id, reason, status, created_at, resolved_at)
- `moderation_actions` (id, report_id, action [hide|warn|ban|escalate], actor_id, created_at)
- `content_blocks` (id, content_type, content_id, blocked_at, blocked_by, reason)  
  - Auto-hide path: content is hidden immediately on report.
- `devices` (id, user_id, device_fingerprint, platform, push_token, created_at, last_seen_at)
- `sessions` (id, user_id, device_id, refresh_token_hash, expires_at, created_at, revoked_at)

### API Endpoints (contract sketch)
- Auth:
  - `POST /auth/root/verify` (root-led onboarding), `POST /auth/invite/accept`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
- Profiles:
  - `GET /profiles/{userId}`, `PATCH /profiles/{userId}` (root/owner scoped)
- Family Tree:
  - `POST /families` (root), `GET /families/{id}`
  - `POST /families/{id}/edges` (add kin_edges), `DELETE /families/{id}/edges/{edgeId}`
  - `GET /families/{id}/tree` (read model; no client inference)
- Relations & Layers:
  - `POST /relationship/compute` (viewer_id, target_id) → returns viewer-scoped relation view and is_elder
  - `GET /layers/{familyId}` → rules/config (thresholds, decay)
- Interactions:
  - `POST /interactions/log` (respect/proud/care/love/laugh/help/message) → server updates `relationship_strength` and layer
  - `GET /interactions/recent?targetId=...` (auditable trail)
- Messaging:
  - `POST /threads`, `GET /threads`, `POST /threads/{id}/messages`, `GET /threads/{id}/messages`
  - Server enforces family-only membership; disable copy/export on web client
- Events & Greetings:
  - `GET /events/templates?country=IN&type=CONDOLENCE`
  - `POST /events` (uses template_id or root-approved custom), `GET /events/{id}`
- Moderation:
  - `POST /moderation/report`, `GET /moderation/status/{contentId}`, `POST /moderation/action` (root/moderator)
- Security:
  - `POST /security/key` (public key for E2E chat), `GET /robots.txt` (disallow indexing)
- Settings/Privacy:
  - `GET /sessions`, `DELETE /sessions/{id}`, `PATCH /settings/privacy`

### Rules & Behaviors
- No client-side relation inference; all `relation_cache` rows are server-computed and time-bounded.
- Interaction weights and decay are server-only; clients just emit signals.
- Respect/Proud interactions are high-weight and age-gated (actor must be younger).
- Cached views are read-only projections; mutations require signed requests.
- Immediate auto-hide on report; moderation actions follow.
- Tokens stored securely; no message content analytics; disable export/copy on web for private messages.
# FamLy
