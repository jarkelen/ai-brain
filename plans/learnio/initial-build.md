# Learnio — Initial Build Plan

Status: Complete
Goal: Build a complete Ruby on Rails 8 animated course platform ("Learnio") with built-in authentication, OpenRouter-powered course generation (with graceful mock fallback), Solid Queue + Turbo Streams real-time progress, a resilient Stimulus 16:9 storyboard player, interactive quizzes, and a dark-mode Udemy/dev-docs aesthetic.


## Phase 1: Foundation, Docker & Rails 8 Setup
- [x] Scaffold Ruby on Rails 8 application with Hotwire (Turbo + Stimulus), Tailwind CSS, SQLite3, Solid Queue, and Active Storage (local disk)
- [x] Configure Docker Compose (`Dockerfile`, `compose.yml`) and environment variables (`GEMINI_API_KEY`, `GEMINI_MODEL`) compatible with `doppler run --`
- [x] Verify Rails boots cleanly inside Docker Compose and assets/Tailwind compile
- [x] We will use this mainly on our smartphone, so make it a PWA by default and also make sure the design is responsive/mobile friendly

## Phase 2: Authentication & User Ownership
- [x] Generate Rails 8 authentication (`User`, `Session`, `SessionsController`, `PasswordsController`, `Authentication` concern)
- [x] Add user registration (`RegistrationsController` + sign-up view) and optional `name` field on `User`
- [x] Style Sign In, Sign Up, and Password Reset views in the dark-mode Learnio theme
- [x] Add `has_many :courses, dependent: :destroy` on `User` and ensure all course/lesson queries are scoped to `Current.user` (association wired; controller scoping follows in Phase 4/5)

## Phase 3: Domain Schema & Models
- [x] Create migrations and models for `Course`, `Lesson`, `Slide` (with `has_one_attached :audio`), and `QuizQuestion`
- [x] Add validations, enums/helpers (status, length_type, visual_type), ordering scopes, and progress calculation helpers (`Course#progress_percentage`, `Slide#effective_duration_seconds`)
- [x] Add SVG sanitization helper (`SvgSanitizer`) to strip unsafe tags/attributes from AI-generated inline `<svg>` markup

## Phase 4: OpenRouter Service, Env Config & Background Generation
- [x] Add `dotenv` gem (`development`, `test` groups), create `.env.example` with `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`, ensure `.env` is ignored in `.gitignore`, and update `compose.yml` to pass `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`
- [x] Build `app/services/openrouter_course_generator.rb` using `Net::HTTP` against OpenRouter Chat Completions API (`https://openrouter.ai/api/v1/chat/completions`) with Structured JSON Output (`response_format: { type: "json_object" }`) and `OPENROUTER_MODEL` (configurable via env var, e.g. `google/gemini-2.5-flash`)
- [x] Include graceful fallback mock generator when `ENV["OPENROUTER_API_KEY"]` is blank so the full flow works immediately without an API key
- [x] Create `GenerateCourseJob` on Solid Queue that persists lessons, slides, and quiz questions and broadcasts real-time updates via `Turbo::StreamsChannel`
- [x] Wire `CoursesController#create` to save course with status `generating`, enqueue `GenerateCourseJob`, and redirect to `/courses/:id`

## Phase 5: Dark-Mode UI, Dashboard & Course Player Layout
- [x] Build shared dark-mode application layout with navigation bar, user menu, flash notifications, and storyboard animation CSS (`anim-fade`, `anim-pop`, `anim-draw`, transitions)
- [x] Build Home / Dashboard (`/`) with New Course form (Topic + Short 3-lesson / Long 8-lesson selector) and course grid with progress bars and status badges
- [x] Build Course Player (`/courses/:id` and `/courses/:id/lessons/:lesson_id`) with collapsible left syllabus sidebar, Turbo-powered completion checkmarks, and live-updating progress percentage
- [x] Wire Turbo Stream subscription on course show page so generating lessons unlock in real time

## Phase 6: Interactive Storyboard Player & Bottom Tabs (Stimulus)
- [x] Build `storyboard_player_controller.js` driving the 16:9 animated stage (`diagram` inline SVG, `code` with highlight lines, `bullets` staggered reveal, `comparison` side-by-side)
- [x] Add synced subtitle bar, Play/Pause, Previous/Next step controls, clickable step timeline/scrubber bar, and speed toggle (`1x`, `1.25x`, `1.5x`)
- [x] Implement resilient `requestAnimationFrame` timeline playback driven by `duration_seconds` (word-count fallback), non-blocking `window.speechSynthesis` Voiceover On/Off toggle, and `<audio>` `timeupdate` hook for Active Storage `.mp3` files
- [x] Build Bottom Tabs (`tabs_controller.js`): Transcript (click paragraph to jump to slide), Interactive Quiz (`quiz_controller.js` with instant feedback & explanations), and Notes / Summary

## Phase 7: Seeds, Tests & Verification

- [x] Start server and verify pages, Turbo Streams, Stimulus targets, and storyboard playback with no errors
