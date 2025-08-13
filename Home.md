Welcome to the YijiaZhao_DECO7230_2025 wiki!
# Zoom VR: The initial design concept of immersive online meetings

## Background

Zoom is one of the most popular online video conferencing platforms today. However, when using traditional PCs and mobile devices, users commonly encounter the following issues:

- Prolonged exposure to screens can cause fatigue;
- Lack of spatial awareness and a sense of “real” presence;
- Dense distribution of information on screens can increase cognitive load;
- Prolonged meetings can make it more difficult for users to concentrate;

---
## Design Goals

1. Provide an immersive virtual meeting environment to enhance the sense of presence.
2. Improve visual fatigue issues to make long meetings more natural.
3. Introduce spatial audio and nonverbal cues to enhance the social experience.
4. Optimise meeting control and interaction mechanisms to suit VR operating habits.
5. Provide a variety of meeting scene templates (such as meeting rooms, lecture halls, etc.).

---
## Initial tasks
### Task 1: Log in and join the meeting

**Goal:** Users can easily enter the meeting space.

**Steps:**
1. Users open Zoom VR.
2. The virtual login interface appears.
3. Users enter the meeting ID.
4. They successfully join the room.

### Task 2: Share Content and Present

**Goal**: Seamlessly present slides or visual materials in an immersive format.

**Steps**:
1. Use hand gesture to open the content sharing menu.
2. Select a file or drag from a floating document tray.
3. Content appears on a virtual whiteboard or holographic panel.
4. Presenter can:
   - Swipe through slides in 3D space;
   - Annotate using hand tracking or controller pointer;
   - Zoom or reposition content in shared space.

### Task 3: Ask questions and send messages

**Goal:** Users can easily express their thoughts and receive feedback smoothly.

**Steps:**
1. The user clicks the floating “Ask a Question” button;
2. The user inputs the question using voice input;
3. A “question mark conversation bubble” appears above the user's virtual avatar;
4. The presenter hovers over the “question mark conversation bubble” using the controller or hand to view the question;
5. The presenter answers the question;
6. The questioner clicks the “Resolved” button, and the bubble disappears.

## 3. Concept Development and Iteration

During Week 2 Studio, I created a **low-fidelity prototype** using paper and card to simulate the core Zoom VR experience. The physical prototype included:

- A circular meeting room with cut-out avatar tokens for participants
- A central virtual whiteboard (represented with paper)
- Hand gesture icons to simulate raising hand, pointing, and interacting
- A floating tool menu represented by foldable panels

### Key Design Explorations

- Compared different room layouts: traditional classroom vs. circular collaborative seating
- Considered multiple **avatar expressions**: speech bubbles, status halos, raised hand icons

### Iterations Based on Feedback

- Shifted from fixed tool menus to floating radial UI anchored to the user's hand for better accessibility
- Added “environment switcher” zone where users can change meeting environment based on context (e.g., focus mode vs. brainstorming)
- Simplified the question-asking process: from button menu → to hand gesture + floating question bubble

These iterations aimed to make the experience more intuitive, immersive, and aligned with XR interaction principles such as embodied input and spatial collaboration.

Prototype photos and interaction sketches will be documented in the [GitHub Wiki](https://github.com/LeahZhao1208/YijiaZhao_DECO7230_2025/wiki/Week-2-Paper-prototyping-draft)
---

## 4. XR Concept and Interactions

### XR Environment

The redesigned Zoom VR application targets **Virtual Reality (VR)** on standalone headsets (e.g. Meta Quest).  
Users join a **360° immersive meeting space**, which can adapt to different meeting contexts:

- **Boardroom** layout for formal meetings
- **Collaborative circle** for team discussions
- **Outdoor retreat** for brainstorming or relaxed sessions

Each environment includes:

- A central **interactive whiteboard or shared screen**
- Participant **avatars with spatial positioning and expression cues**
- Floating menus/tools accessible via hand gestures

---

### Core XR Interactions

| Interaction Type | Implementation in Zoom VR |
|------------------|-----------------------------|
| **Hand Gestures** | Raise hand, draw on whiteboard, swipe slides, confirm/decline actions |
| **Voice Commands** | Join meeting, mute/unmute, switch environments |
| **Floating UI Panels** | Contextual tools appear near the user's hand when needed |
| **Avatar Cues** | Status halos (mute/speak), floating speech/question bubbles |

These interactions were designed to reduce interface friction and create an embodied, intuitive user experience.

---

### Visual Prototypes

Hand-drawn sketches and photos of the Week 2 paper prototype illustrate:

- Avatar seating layout and spatial arrangement
- Gesture-based whiteboard interaction
- Floating radial menu triggered by hand position
- Scene switching via a “context portal” icon in room

## 5. Initial Testing Plan

### 5.1 Features and Interactions to Test

- Effectiveness of hand gestures for common actions (e.g. raising hand, slide navigation)
- Usability of floating UI panels for quick tool access without breaking immersion
- Clarity and visibility of avatar cues (e.g. question bubbles, mute status)
- Usefulness of voice commands in reducing manual menu navigation

### 5.2 Key Assumptions

- Users will find hand gestures more natural than traditional controller input
- Floating UI tools will feel less disturbed and allow for more smooth workflow.
- Visual cues (e.g. raised hand icons, status halos) will improve communication clarity
- Voice commands will reduce interaction friction and enhance focus

### 5.3 What We Need to Learn & Data to Collect

| Question | Data Collection Method |
|----------|------------------------|
| Are gestures intuitive and accurate? | Observe task completion rate and error frequency during use |
| Do users prefer floating menus over fixed UI? | Post-session Likert-scale questionnaire + user interviews |
| Are avatar cues noticeable and helpful? | Think-aloud feedback + observational notes |
| Do voice commands reduce menu reliance? | Measure usage frequency of voice vs. manual tools |
