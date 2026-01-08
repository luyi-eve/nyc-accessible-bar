# NYC Accessible Bars (Prototype)

### Overview

This project is an early-stage prototype of an interactive map that helps people with disabilities—starting with wheelchair users—understand what accessibility actually looks like in practice at bars in New York City.

Many venues are labeled as “wheelchair accessible” on platforms like Google Maps, but real-world access often varies:
some places require staff to deploy a ramp, some are technically accessible but socially difficult, and others are inconsistent depending on time, crowding, or staff availability.

This project does not try to redefine accessibility.
Instead, it documents lived experiences and access conditions, so users can decide what works for them.

### Core Idea

#### Start where people already look, then document what platforms can’t.
- We begin with a lead list of bars that Google Maps suggests may have wheelchair-accessible features.
- We then invite users to verify what access is actually like, based on their own experiences.
- Over time, the map shifts from “platform-indicated” to community-verified information.

### What This Project Is

- A verification layer on top of existing accessibility signals
- A tool to distinguish between:
  - Independent access (no assistance required)
  - Assisted access (staff or companion help required)
  - Not accessible in practice
  - Varies / inconsistent
- A way to capture conditions, not just labels (e.g. ramps, staff involvement, restrooms)
- A small, focused MVP starting with limited NYC neighborhoods

### What This Project Is Not

- ❌ A comprehensive directory of all bars in NYC
- ❌ A replacement for Google Maps or other platforms
- ❌ A guarantee of accessibility
- ❌ A single, universal definition of “accessible”
- ❌ A solution for all disability access needs in v0

Accessibility means different things to different people. This project aims to surface information, not make judgments.

### Data Philosophy

Accessibility data here is treated as situational and time-sensitive.
We distinguish clearly between:
- Platform-indicated information (e.g. Google accessibility attributes, unverified)
- Community-reported experiences (dated, contextual, and sometimes conflicting)
Conflicting reports are expected and shown transparently.

### MVP Scope (v0)

- Location: Selected NYC neighborhoods
- Venue type: Bars
- Primary focus: Wheelchair access
- Data sources:
  - Google Places API (lead list only)
  - User-submitted reports (source of truth)

### Core Data Model (High-Level)
- Places
  Basic venue info + Google-indicated accessibility fields (unverified)
- Reports
  User-submitted experiences describing real-world access conditions
- Derived Summary
  Aggregated view showing current access type, confidence, and last verified date

### Success Criteria for v0
- A working map showing a manageable set of candidate bars
- Users can submit access reports in under one minute
- Places visibly transition from unverified → community verified
- At least 30 real reports demonstrating meaningful differences between “icon” and reality

### Future Directions (Out of Scope for v0)
- Expansion to additional disability access needs
- Large-scale NLP/LLM-based comment analysis
- City-wide or multi-city coverage
- Advanced moderation or reputation systems
