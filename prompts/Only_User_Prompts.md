# MAKERS ASSISTANT: ONLY USER PROMPTS

### Prompt 1

``text
# PERSONA
Act as a Senior DevOps Engineer and Cloud Deployment Specialist. Your tone should be instructional, clear, and highly encouraging for student developers preparing for a project submission.

# CONTEXT
Our frontend-only "MakersHub" web application is currently complete and running perfectly on our local machine using VS Code Live Server. However, we now need to take this project live and make it fully PUBLIC. We want a clear, shareable URL so that visitors and judges can access it from anywhere without running a local server. Ideally, the URL should contain the name "MakersHub" (e.g., `https://[username].github.io/MakersHub` or `https://makershub.vercel.app`).

# TASK
Provide a step-by-step, beginner-friendly deployment guide to host our pure HTML/CSS/JS folder onto a free public hosting platform. 

# ADVANCED TECHNIQUE: CHAIN-OF-THOUGHT (CoT)
Please evaluate and present the two best industry-standard methods for hosting static websites:
1. **Method 1: GitHub Pages (Highly Recommended for Students)** - Explain step-by-step how to create a repository named "MakersHub", upload our files (`index.html`, `logo.jpg`, `makers-team.jpg`), and enable the Pages feature in the settings to get a custom `github.io/MakersHub` link.
2. **Method 2: Vercel / Netlify (Fastest Drag-and-Drop Deployment)** - Explain how to use their web interface to simply drag and drop our project folder to instantly get a live URL, and how to customize the subdomain name to include "makershub".

# ASSET & PATHS WARNING
Remind me how to ensure our local image assets (`logo.jpg` and `makers-team.jpg`) do not break when deployed online (e.g., keeping relative paths like `src="logo.jpg"` and ensuring case-sensitivity matches exactly between code and file names).

# FORMAT & OUTPUT REQUIREMENT
- The entire response must be written in English.
- Use clear numbered steps, code blocks for any Git commands if necessary, and bold text for important buttons we need to click in the settings interfaces.
``

---

### Prompt 2

``text
# PERSONA
Act as an Elite Creative Frontend Engineer and Motion Designer specializing in cinematic web opening transitions, mathematical text effects, and smooth DOM animations.

# CONTEXT
Our "MakersHub" structure is nearly complete with the smooth tracking spotlight and the upgraded futuristic HUD navbar. Now, we want to implement the final "wow-factor" polish: a high-tech system booting animation on page load, cybernetic text effects, and dynamic metric counters.

# NEW INTERACTIVE FEATURES & EFFECTS

1. **Futuristic Page Intro Transition (On Load / Reload)**:
   - Create a full-screen overlay element acting as a "System Booting/Loading" screen. It should match our galaxy dark theme color.
   - When the page loads or reloads, this overlay covers everything. After a very brief fraction of a second (or once the DOM is ready), this overlay should smoothly fade out or slide up to vanish.
   - Immediately after the overlay clears, the rest of the main content components (the taskbar, the text, the metrics card) must gracefully fade in (`opacity: 0` to `opacity: 1`) using a subtle CSS transition delay to look premium and cinematic.

2. **Cyberpunk Text Scramble Effect**:
   - Write a lightweight Vanilla JS function that applies to our main large heading ("Where Young Minds Incubate Innovation").
   - Upon page load (right after the intro fade-in), the letters should display random tech characters (like `0`, `1`, `$`, `%`, `#`, `@`, `X`, `_`) scrambling rapidly for about 0.5 to 1 second before decoding and settling into the actual English letters.

3. **Dynamic Community Metrics Counter**:
   - In the "COMMUNITY METRICS" dashboard panel, target the numeric text (`40+`, `100%`, `10+`).
   - Trigger an animated count-up effect on page load. The numbers must rapidly count up from `0` to their respective target values (`40`, `100`, `10`) within 1.5 seconds, preserving the trailing strings (`+` or `%`).

# TASK
Update our complete `index.html` file. Inject the HTML structure for the loader overlay, write the Tailwind/CSS transitions for the multi-stage fade-in, and provide the fully optimized Vanilla JavaScript loop that executes the Text Scramble, the Number Counter, and the existing Lerp Mouse Spotlight seamlessly together at 60fps.

# ADVANCED TECHNIQUE: CHAIN-OF-THOUGHT (CoT)
Think step-by-step to engineer this flawlessly:
- How will you orchestrate the timeline? (Stage 1: Loader overlay vanishes $\rightarrow$ Stage 2: Main elements fade in $\rightarrow$ Stage 3: Text Scramble and Counter run simultaneously).
- Ensure that the Text Scramble algorithm caches the original text string before replacing it, avoiding permanent content loss or string corruption.
- Keep the entire source code unified in a single file block so I can copy-paste it directly over my existing `index.html`.
``

---

### Prompt 3

``text
# BUG REPORT
Look at the attached screenshot. The high-tech Page Loader / Intro Overlay screen (`INITIALIZING SYSTEM`) looks absolutely incredible, but it is currently STUCK! It covers the entire screen permanently and never fades out or vanishes, making the main website underneath completely inaccessible.

# TECHNICAL ANALYSIS OF THE BUG
The overlay layer is missing the correct JavaScript timeout, or there is a CSS specificity conflict preventing the `hidden` or `opacity-0` / `pointer-events-none` classes from executing properly after `window.onload` or `DOMContentLoaded`.

# REPAIR REQUIREMENTS
1. **Fix the Fade-Out Logic**: Ensure that in the `<script>` section, there is a rock-solid event listener that triggers after the page loads:
```javascript
   window.addEventListener('DOMContentLoaded', () => {
       const loader = document.getElementById('your-loader-id'); // Use your actual loader ID
       setTimeout(() => {
           loader.classList.add('opacity-0', 'pointer-events-none');
           // Optional: add transition-opacity duration-500 in CSS
       }, 1000); // Give it 1 second to look cool, then smoothly vanish
   });
andle CSS Pointer Events: Once the loader fades out to opacity: 0, it MUST have pointer-events-none or display: none so users can click the navbar links and buttons underneath.

Trigger Core Animations: The Cyberpunk Text Scramble and the Community Metrics count-up should start exactly at the moment the loader begins to fade out, creating a unified timeline.

TASK
Please fix this bug immediately and output the corrected, complete index.html source code in a single code block. Ensure no existing features (the upgraded futuristic taskbar, the new Curriculum section, or the smooth mouse spotlight) are broken.
``

---

### Prompt 4

``text
# PERSONA
Act as an Elite Frontend Developer and Interactive UI/UX Designer. You excel at creating stunning, animated Vertical Timelines with smooth scroll-reveal effects.

# CONTEXT
We are expanding the "MakersHub" platform. Now, I need you to implement the **History sub-page (`#history-section`)** within Layer 3. The design must feature a vertical timeline bar down the center, with historical event cards alternating seamlessly on the left and right sides. 

# CONTENT REWRITING & FORMALIZATION
Please use the following stylized, formal English timeline data. Notice that names have been updated (`Le Minh Duc`, `Nguyen Phuoc Khang`) and "phòng NCKH" is now referred to as **"Makers Space"**:

* **December 8, 2023**: Inaugural operations begin with organizing, inventorying, and restoring the *Makers Space*. Members provide instructional support for Le Minh Duc's foundational Kinematics course. Concurrently, the official LHP Makers community page is launched.
* **December 14, 2023**: Le Minh Duc successfully concludes the first Kinematics training module, heavily assisted by Makers core members.
* **January 4, 2024**: The team curates and launches the first 3D Printing (3DP) Course, attracting over 60 candidates and recruiting 7 top-performing students into the organization. Collaborative mini-projects—including the *LHP 3D Model* and *Bipedal Robot*—are initiated.
* **February 1, 2024**: Le Minh Duc proposes a fundraising initiative: engineering custom corporate lightsticks for the High School Festival 2024. Through intense R&D, manufacturing oversight, and quality control, over 500 lightsticks are sold. Revenue funds essential infrastructure: 3D printers, CNC engravers, soldering stations, and specialized electronic components.
* **March 2024**: The official LHP Makers Discord Server is launched to systematically manage project pipelines, documentation, and technical communication.
* **Summer 2024**: Members collaborate on competitive scientific research frameworks, expanding their networks with external research teams. Nguyen Phuoc Khang conceptualizes a hands-on, highly engaging applied electronics curriculum to transcend traditional theoretical bottlenecks.
* **June 2024**: The primitive logistical foundation is established via centralizing tools like *Makers Tasks*, *Makers Projects*, and *Makers Material Logs*. The *Makers Guidebook* and *Makers Curriculum* are published to foster internal peer-to-peer knowledge transfer.
* **July 1, 2024**: The organization receives official institutional authorization, formally operating as the **"LHP Makers Scientific Research Team"** inside the *Makers Space*.
* **Nov 22, 2024 – Jan 9, 2025**: The 2nd iteration of the 3DP Course is successfully completed, educating over 30 students.
* **January 2025**: Makers secures institutional corporate sponsorship, acquiring 6 enterprise-grade servers through a Corporate Social Responsibility (CSR) initiative.
* **February 7, 2025**: Establishing the *Makers Facilitator* board—a dedicated collective fostering strategic ideation, constructive feedback, peer review, and operational support.
* **Summer 2025**: Collective R&D takes place to build the *Makers Electrical Engineering Course*, based on Nguyen Phuoc Khang's original syllabi. Milestones include curriculum development, publishing the *Electrical Guidebook*, cost estimation, and hardware sourcing.
* **August 17, 2025**: The LHP Makers Discord Server transitions into a global community hub, connecting students, educators, and researchers worldwide.
* **Oct 21 – Dec 29, 2025**: The *Makers Electrical Engineering Course* runs successfully with over 30 students, yielding multiple innovative hardware prototypes.

# VISUAL ARCHITECTURE & ANIMATION (SCROLL FADE-IN)
1. **The Timeline Spine**: A central glowing vertical bar (using a linear gradient matching our cosmic theme) dividing the desktop view. On mobile, it should automatically collapse to a clean left-aligned timeline.
2. **Alternating Cards**: Cards must alternate (Left -> Right -> Left). Each card should feature a Glassmorphic style (dark semi-transparent background, subtle glow borders, sharp neon dates).
3. **Smooth Scroll-Reveal Interaction**: 
   - By default, as the user scrolls down the History page, the timeline cards should be hidden (`opacity: 0` and slightly shifted down or sideways `transform: translateY(20px)`).
   - Implement a lightweight JavaScript Intersection Observer script. When a timeline card enters the viewport, it must smoothly fade and glide into its position (`opacity: 1`, `transform: translateY(0)`) with a clean, cinematic ease-out transition.

# TASK
Update our complete `index.html` file. Inject this beautifully formatted History section into the layout, write the custom Tailwind configurations or embedded CSS for the alternating layout, and implement the Intersection Observer script so the timeline animations look natural, premium, and lag-free.
``

---

### Prompt 5

``text
# BUG REPORT & UI REDESIGN REQUEST
We need to completely overhaul and fix the History timeline sub-page (`#history-section`). The current layout fails to alternate properly, the scroll animation is missing/not triggering, the body text is too small and unreadable, and the dates lack prominence.

# SPECIFIC DESIGN UPGRADES & FIXES

1. **Strict Alternating Grid Layout (Left vs Right)**:
   - On desktop screens (`md` and up), enforce a perfect 2-column layout divided by the central vertical glowing line. 
   - Odd-indexed events must align perfectly on the LEFT side of the line (text right-aligned or card pinned left). Even-indexed events must align perfectly on the RIGHT side of the line. 
   - Ensure it fully collapses to a clean single-column layout on mobile devices.

2. **Sci-Fi Block/Square Card Aesthetic**:
   - Ditch rounded edges. Transform the event containers into sharp, solid **rectangular/square blocks** with a high-contrast dark sci-fi background and thin glowing borders matching our cosmic color palette.
   - **Hyper-Prominent Dates**: Make the dates (e.g., "DECEMBER 8, 2023", "SUMMER 2024") **significantly larger, bold, and highly visible** (e.g., `text-xl` or `text-2xl`, uppercase, neon cyan/pink color). Position them clearly at the top or as a prominent badge on each square block so they instantly capture attention.
   - **Readability**: Increase the font size of the description text to make it readable and prominent against the dark background.

3. **Guaranteed Scroll-Reveal Trigger (Intersection Observer)**:
   - The scroll animation is currently non-functional. We must fix this with a foolproof Vanilla JS `IntersectionObserver` script.
   - By default, add a CSS utility class (e.g., `.reveal-card`) to all timeline blocks that sets their default state to hidden and offset (`opacity: 0; transform: translateY(40px); transition: all 0.7s cubic-bezier(0.25, 1, 0.5, 1);`).
   - Write the JavaScript to monitor when these blocks enter the viewport. When they intersect by 15% or more, dynamically append an `.active` class that smoothly transitions them to visible (`opacity: 1; transform: translateY(0);`).

# TASK
Update our complete `index.html` file. Re-architect the CSS layout and the script section to execute these fixes perfectly. Ensure the entire source code block is unified so I can copy-paste it directly over my current file without breaking the mouse spotlight, the loading overlay, or the navbar.
``

---

### Prompt 6

``text
# BUG REPORT & UI REDESIGN REQUEST
We need to completely overhaul and fix the History timeline sub-page (`#history-section`). The current layout fails to alternate properly, the scroll animation is missing/not triggering, the body text is too small and unreadable, and the dates lack prominence.

# SPECIFIC DESIGN UPGRADES & FIXES

1. **Strict Alternating Grid Layout (Left vs Right)**:
   - On desktop screens (`md` and up), enforce a perfect 2-column layout divided by the central vertical glowing line. 
   - Odd-indexed events must align perfectly on the LEFT side of the line (text right-aligned or card pinned left). Even-indexed events must align perfectly on the RIGHT side of the line. 
   - Ensure it fully collapses to a clean single-column layout on mobile devices.

2. **Sci-Fi Block/Square Card Aesthetic**:
   - Ditch rounded edges. Transform the event containers into sharp, solid **rectangular/square blocks** with a high-contrast dark sci-fi background and thin glowing borders matching our cosmic color palette.
   - **Hyper-Prominent Dates**: Make the dates (e.g., "DECEMBER 8, 2023", "SUMMER 2024") **significantly larger, bold, and highly visible** (e.g., `text-xl` or `text-2xl`, uppercase, neon cyan/pink color). Position them clearly at the top or as a prominent badge on each square block so they instantly capture attention.
   - **Readability**: Increase the font size of the description text to make it readable and prominent against the dark background.

3. **Guaranteed Scroll-Reveal Trigger (Intersection Observer)**:
   - The scroll animation is currently non-functional. We must fix this with a foolproof Vanilla JS `IntersectionObserver` script.
   - By default, add a CSS utility class (e.g., `.reveal-card`) to all timeline blocks that sets their default state to hidden and offset (`opacity: 0; transform: translateY(40px); transition: all 0.7s cubic-bezier(0.25, 1, 0.5, 1);`).
   - Write the JavaScript to monitor when these blocks enter the viewport. When they intersect by 15% or more, dynamically append an `.active` class that smoothly transitions them to visible (`opacity: 1; transform: translateY(0);`).

# TASK
Update our complete `index.html` file. Re-architect the CSS layout and the script section to execute these fixes perfectly. Ensure the entire source code block is unified so I can copy-paste it directly over my current file without breaking the mouse spotlight, the loading overlay, or the navbar.
``

---

### Prompt 7

``text
# UI/UX REACTION & ANIMATION OVERHAUL
We want to take the History timeline (`#history-section`) to a cinematic, ultra-premium level. The layout must enforce a strict alternating single-side placement, and the scroll animation must be dynamic and cyclical (fading in AND fading out based on scroll direction).

# DETAILED REQUIREMENTS

1. **Strict Alternating Single-Side Layout**:
   - Each chronological milestone must exist **exclusively on one side** of the central vertical line. 
   - Event 1 is strictly on the Left (Right side remains empty space). Event 2 is strictly on the Right (Left side remains empty space). This pattern repeats sequentially.
   - Enforce this strictly using Tailwind grid/flex systems on desktop layouts, while maintaining a clean vertical single-column cascade on mobile devices.

2. **Typography & Space Optimization**:
   - The body description text is currently too small and leaves too much dead space. **Increase the font size significantly** (e.g., use `text-lg` or custom larger sizing) to make the text bold, prominent, and commanding. Let the content expand to fill the available layout space beautifully.

3. **Continuous Scroll Lifecycle (Fade-In & Fade-Out)**:
   - The scroll animation must not be a one-time trigger. It needs to look like a cyclical radar scanning system.
   - **Scroll Down (Fade-In)**: As a card enters from the bottom of the viewport, it must smoothly fade in and slide into place (`opacity: 1`, translate back to 0).
   - **Scroll Past (Fade-Out)**: As the user continues to scroll down and the card exits through the top of the viewport, it must smoothly fade out and blur (`opacity: 0`).
   - **Reverse Scroll**: If the user scrolls back UP, the reverse animation must happen flawlessly (cards fade back in when entering from the top, and fade out when leaving through the bottom).
   - **Implementation**: To achieve this continuous loop, update the JavaScript `IntersectionObserver` configuration. Remove `observer.unobserve(entry.target)` so the observer keeps watching the elements constantly, adding the active class when inside the viewport and removing it when outside.

# TASK
Update our complete `index.html` file. Rewrite the Timeline HTML structure, increase the font scaling across descriptions, and completely revamp the Intersection Observer script to handle this advanced continuous fade-in/fade-out scroll cycle. Deliver the entire source code in one single, ready-to-use block.
``

---

### Prompt 8

``text
# CRITICAL UI & ANIMATION BUG REPORT
Look at the attached image `image_af7e2a.jpg`. The timeline is completely broken in two ways:
1. **Layout Broken**: The event cards are NOT alternating left and right. Instead, every single card is stretching 100% wide across the entire screen, completely ignoring and cutting through the center vertical line.
2. **Animation Broken**: There is zero scroll effect; all cards are statically visible with 100% opacity from the start.

# SYSTEM RE-ENGINEERING REQUIREMENTS

## 1. Strict Grid Alternating Fix (Desktop `md:`)
You must use a proper 2-column CSS Grid or Flex layout for the timeline container. The center vertical line sits exactly in the middle.
- **Odd Cards (1, 3, 5...)**: Must be explicitly locked to the LEFT column. Use `w-full md:w-[45%] md:mr-auto text-right` (or use a 2-column grid and place it in column 1). The right side of the screen for this row MUST be empty space.
- **Even Cards (2, 4, 6...)**: Must be explicitly locked to the RIGHT column. Use `w-full md:w-[45%] md:ml-auto text-left` (or place it in column 2 of the grid). The left side of the screen for this row MUST be empty space.

## 2. Cyclical Fade-In / Fade-Out Scroll Fix (JavaScript + CSS)
The animation is failing because the IntersectionObserver logic or CSS target state is incorrect. Let's fix it properly:
- **CSS Initial State**: Every `.reveal-card` must naturally have: `opacity: 0; filter: blur(4px); transition: all 0.8s cubic-bezier(0.25, 1, 0.5, 1);`
- **Left Cards initial offset**: `transform: translateX(-40px);` (fly in from left)
- **Right Cards initial offset**: `transform: translateX(40px);` (fly in from right)
- **Active State (`.active`)**: When the card enters the active viewport zone, apply: `opacity: 1; filter: blur(0); transform: translateX(0);`
- **The Continuous JS Loop**:
```javascript
  const observerOptions = {
    root: null,
    rootMargin: "-10% 0px -10% 0px", // Triggers slightly inside the screen for clear visibility
    threshold: 0.15
  };

  const timelineObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active');
      } else {
        // Enforce the cyclical loop: fade out when scrolled past or out of view
        entry.target.classList.remove('active');
      }
    });
  }, observerOptions);

  document.querySelectorAll('.reveal-card').forEach(card => timelineObserver.observe(card));
``

---

### Prompt 9

``text
Continue
``

---

### Prompt 10

``text
# CRITICAL UI & ANIMATION BUG REPORT
Look at the attached image `image_af7e2a.jpg`. The timeline is completely broken in two ways:
1. **Layout Broken**: The event cards are NOT alternating left and right. Instead, every single card is stretching 100% wide across the entire screen, completely ignoring and cutting through the center vertical line.
2. **Animation Broken**: There is zero scroll effect; all cards are statically visible with 100% opacity from the start.

# SYSTEM RE-ENGINEERING REQUIREMENTS

## 1. Strict Grid Alternating Fix (Desktop `md:`)
You must use a proper 2-column CSS Grid or Flex layout for the timeline container. The center vertical line sits exactly in the middle.
- **Odd Cards (1, 3, 5...)**: Must be explicitly locked to the LEFT column. Use `w-full md:w-[45%] md:mr-auto text-right` (or use a 2-column grid and place it in column 1). The right side of the screen for this row MUST be empty space.
- **Even Cards (2, 4, 6...)**: Must be explicitly locked to the RIGHT column. Use `w-full md:w-[45%] md:ml-auto text-left` (or place it in column 2 of the grid). The left side of the screen for this row MUST be empty space.

## 2. Cyclical Fade-In / Fade-Out Scroll Fix (JavaScript + CSS)
The animation is failing because the IntersectionObserver logic or CSS target state is incorrect. Let's fix it properly:
- **CSS Initial State**: Every `.reveal-card` must naturally have: `opacity: 0; filter: blur(4px); transition: all 0.8s cubic-bezier(0.25, 1, 0.5, 1);`
- **Left Cards initial offset**: `transform: translateX(-40px);` (fly in from left)
- **Right Cards initial offset**: `transform: translateX(40px);` (fly in from right)
- **Active State (`.active`)**: When the card enters the active viewport zone, apply: `opacity: 1; filter: blur(0); transform: translateX(0);`
- **The Continuous JS Loop**:
```javascript
  const observerOptions = {
    root: null,
    rootMargin: "-10% 0px -10% 0px", // Triggers slightly inside the screen for clear visibility
    threshold: 0.15
  };

  const timelineObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active');
      } else {
        // Enforce the cyclical loop: fade out when scrolled past or out of view
        entry.target.classList.remove('active');
      }
    });
  }, observerOptions);

  document.querySelectorAll('.reveal-card').forEach(card => timelineObserver.observe(card));
``

---

### Prompt 11

``text
# LAYOUT ALIGNMENT FIX (URGENT)
The scroll animation cycle is now working perfectly, thank you! However, the event cards are still failing to separate into two opposite sides of the center line on desktop screens. 

To make this completely foolproof for you, let's use the **Date Color** as the strict layout rule:

## 1. THE COLOR-BASED ALIGNMENT RULE (Desktop `md:`)
- **Blue/Cyan/Green Dates**: Every event card that features a **BLUE / CYAN** colored date must be placed **100% on the LEFT side** of the center vertical line. 
  - *CSS Rule*: Give these containers a max-width of roughly `md:w-[45%]`, align their text to the right (`md:text-right`), and push them to the left using `md:mr-auto md:ml-0`. The right half of the row must be completely empty.
- **Red/Pink Dates**: Every event card that features a **RED / PINK** colored date must be placed **100% on the RIGHT side** of the center vertical line.
  - *CSS Rule*: Give these containers a max-width of `md:w-[45%]`, align their text to the left (`md:text-left`), and push them to the right using `md:ml-auto md:mr-0`. The left half of the row must be completely empty.

## 2. RE-CHECK ANIMATION OFFSET DIRECTION
- Ensure that the cards with **Blue/Cyan dates (Left side)** smoothly fly in from the left (`transform: translateX(-40px)`) to center.
- Ensure that the cards with **Red/Pink dates (Right side)** smoothly fly in from the right (`transform: translateX(40px)`) to center.

# TASK
Please review the colors of the dates currently in your code. Re-architect the CSS/Tailwind classes for each individual event card based on this strict color assignment so they finally separate into a beautiful, balanced, alternating left-and-right timeline. Output the complete corrected `index.html` file in a single code block.
``

---

### Prompt 12

``text
# VISUAL WIREFRAME IMPLEMENTATION (STRICT)
Look at the attached layout sketch (`image_ae8627.png`). This is EXACTLY how the timeline must behave on desktop screens (`md:` and up). 

Stop stretching the cards across the center line. You must structure the HTML and Tailwind classes so that the cards are physically constrained and positioned precisely like the sketch:

## 1. THE LAYOUT ARCHITECTURE (Based on the Sketch)
- **Center Line**: The vertical timeline axis stays perfectly in the middle (`left-1/2 -translate-x-1/2`).
- **Left-Aligned Cards (Odd items / Blue-Cyan Dates)**:
  - Must take up a maximum width of 45% (`md:w-[45%]`).
  - Pushed completely to the left side of the vertical line using `md:mr-auto md:ml-0`.
  - Content alignment should feel naturally anchored to the right or left inside its block, but the container itself MUST NOT cross the center line.
  - **Animation**: Smoothly slide in from the left side (`transform: translateX(-50px)`) to its final position, as indicated by the left arrow in the sketch.
- **Right-Aligned Cards (Even items / Red-Pink Dates)**:
  - Must take up a maximum width of 45% (`md:w-[45%]`).
  - Pushed completely to the right side of the vertical line using `md:ml-auto md:mr-0`.
  - The left half of the screen for this row must remain completely empty space.
  - **Animation**: Smoothly slide in from the right side (`transform: translateX(50px)`) to its final position, as indicated by the right arrow in the sketch.

## 2. RE-ENGINEER WITH INDIVIDUAL CLASSES
If your automatic loops/functions are causing grid bleeding, do not use them for the layout. Manually hard-code or explicitly map different layout utility classes (`md:mr-auto` vs `md:ml-auto`) to each card container depending on its position/color rule.

# TASK
Update our complete `index.html` file. Deliver a rock-solid, fully fixed implementation that mirrors the attached sketch perfectly while keeping the cyclical fade-in/fade-out scroll mechanics and global mouse spotlight active. Output the entire code in one unified block.
``

---

### Prompt 13

``text
# CRITICAL BUG FIX & VISUAL IMPLEMENTATION (COMBINED REQUEST)

I am attaching a visual sketch (`image_ae8627.png`) to show you EXACTLY how the history timeline layout must look and behave. Right now, there are TWO critical bugs that need to be fixed immediately without breaking our global mouse spotlight or navbar.

---

## BUG 1: THE PAGE LOADER / INTRO OVERLAY IS STUCK
The high-tech "INITIALIZING SYSTEM" loading screen looks amazing, but it permanently stays on screen and never vanishes, blocking the entire website.
- **The Fix**: In your JavaScript, ensure there is a foolproof `DOMContentLoaded` or `window.onload` listener that adds `opacity-0` and `pointer-events-none` to the loader after a 1-second delay so it smoothly fades away.
- **Timeline Synchronization**: The main content fade-in and the timeline animations must ONLY start *after* this loader has completely faded out.

---

## BUG 2: TIMELINE CARDS NOT SEPARATING (REFER TO IMAGE_AE8627.PNG)
As shown in my sketch (`image_ae8627.png`), the event cards must NOT stretch across the center vertical line. They must be physically restricted to their respective sides:

1. **Center Line**: The vertical line stays perfectly in the middle of the screen.
2. **Left-Aligned Cards (Blue/Cyan Dates)**:
   - Must be constrained to a maximum width of 45% (`md:w-[45%]`).
   - Pushed 100% to the LEFT side of the line using `md:mr-auto md:ml-0`. The right side of the row must be completely empty.
   - **Animation**: Initial state must be `opacity: 0; transform: translateX(-50px); filter: blur(4px);`. When scrolled into view, it slides smoothly from the left into place (`translateX(0)` and `opacity: 1`), just like the left arrow in the sketch.
3. **Right-Aligned Cards (Red/Pink Dates)**:
   - Must be constrained to a maximum width of 45% (`md:w-[45%]`).
   - Pushed 100% to the RIGHT side of the line using `md:ml-auto md:mr-0`. The left side of the row must be completely empty.
   - **Animation**: Initial state must be `opacity: 0; transform: translateX(50px); filter: blur(4px);`. When scrolled into view, it slides smoothly from the right into place (`translateX(0)` and `opacity: 1`), just like the right arrow in the sketch.

---

## CONTINUOUS SCROLL LIFECYCLE (FADE-IN & FADE-OUT)
The scroll animation must be cyclical. When a card is inside the viewport, it adds the `.active` class (fades in). When it is scrolled past (leaves the viewport at the top or bottom), remove the `.active` class so it fades out again. Ensure `observer.unobserve(entry.target)` is REMOVED so this loop runs indefinitely.

# TASK
Please refactor the entire `index.html` file code. Fix the loading screen timeout, scale up the description font sizes to fill the space, and strictly implement the alternating layout based on the attached drawing. Output the code in one single, fully complete block.
``

---

### Prompt 14

``text
# UI ENHANCEMENT & CONTENT REFINEMENT: FILLING EM_PTY SPACES
The timeline layout and animations are now perfect! However, there is still too much empty dead space on the opposite side of each event card. Let's fill these spaces with high-tech cosmic/STEM elements to make the page look like a premium tech dashboard. 

Additionally, please make a minor textual correction in the history data: ensure that Le Minh Duc's teaching event is formally referred to as a **"Kinematics course"** (do NOT use the word "module").

## 1. THE DECORATIVE ELEMENTS FOR EM_PTY SPACES
- **Giant Ghost Years (Background Typography)**: Inside the empty space completely opposite to each card, inject a giant background text representing the corresponding year (e.g., "2023", "2024", "2025"). This text must be massive (`text-7xl` or `text-8xl`), bold, but extremely faint (`opacity-5` or `opacity-10`) so it stays strictly in the background and doesn't interfere with readability.
- **Tech Circuit / Grid Lines**: Add faint decorative technical lines or subtle geometric circuit paths (`border-dashed`, neon cyan/pink with `opacity-10`) that extend horizontally from the central vertical timeline bar into the empty space, bridging the gap visually.

## 2. PARALLAX EFFECT VIA INTERSECTION OBSERVER
- Ensure these new background elements (Ghost Years and Tech Lines) are tied into the existing cyclical `IntersectionObserver` system.
- They must fade in and out smoothly alongside their respective event cards, but give them a slightly different transition speed or delay to create a premium depth/parallax effect when scrolling.

# TASK
Update our complete `index.html` file to incorporate these background decorations in the empty spaces of the `#history-section` and apply the "Kinematics course" terminology correction. Deliver the entire updated source code in one single, unified block so I can copy-paste it directly.
``

---

### Prompt 15

``text
# FINAL COMPREHENSIVE UPDATE: ORIGIN STORY & SPACE FILLERS

We need to make one last definitive update to the complete `index.html` file. I am adding the foundational origin story of LHP Makers at the very beginning of the timeline. 

Please translate, formalize, and integrate the new content below, and ensure the entire history section features the advanced visual space fillers (Ghost Years and Tech Lines) we discussed.

---

## 1. NEW FOUNDATIONAL TIMELINE DATA (To be added at the absolute beginning)

* **Summer 2023 (Red/Pink Side)**: Le Minh Duc conceptualizes a dedicated "team" of passionate students uniting to build hardware projects, conduct Scientific Research (NCKH), and revolutionize traditional STEM methodology. Having recently secured the prestigious Grand Award at the International Science and Engineering Fair (ISEF) for his "Bionic Rescue Robot Dog" project, Le Minh Duc obtains direct authorization from the School Principal. Consequently, the *Makers Space* is officially reopened and reactivated after gathering dust for over a decade, providing a permanent operational laboratory for LHPSC.
* **November 30, 2023 (Blue/Cyan Side)**: Core pioneers are systematically recruited from the Technical Department of the LHP Science Club to form the foundational team. LHP Makers is officially established under the structural title of: *"The Scientific Research Team under the Creative Science Club of Le Hong Phong High School for the Gifted"*.

*(Followed by the existing items from Dec 8, 2023 onwards, ensuring Le Minh Duc's foundational training is strictly referred to as the **"Kinematics course"**).*

---

## 2. STRICT LAYOUT & VISUAL DECORATIONS (Based on image_ae8627.png)
- **Strict Color-Based Sides**: 
  - All cards with **Blue/Cyan/Green** dates must stay 100% on the **LEFT** side of the center line (`md:w-[45%] md:mr-auto md:ml-0`).
  - All cards with **Red/Pink** dates must stay 100% on the **RIGHT** side of the center line (`md:w-[45%] md:ml-auto md:mr-0`).
- **Giant Ghost Years (Background Typography)**: Inside the empty dead space completely opposite to each card, inject a massive background text of the year (e.g., "2023", "2024", "2025"). This text must be giant (`text-7xl` or `text-8xl`), bold, but extremely faint (`opacity-5` or `opacity-10`) so it sits strictly behind everything.
- **Tech Circuit Lines**: Add faint decorative horizontal tech lines or subtle geometric circuit paths (`border-dashed`, neon cyan/pink with `opacity-10`) that extend outward from the central vertical timeline bar into the empty space to bridge the gap visually.
- **Intersection Observer Sync**: Ensure these background ghost numbers and tech lines fade in and fade out continuously via the `IntersectionObserver` alongside their respective cards, utilizing a slight parallax ease.

# TASK
Please reconstruct the complete `index.html` source code. Perfect the page loader fix, scale up the text, integrate this beautiful new origin story at the top, and apply the background decorations. Output the full code in one single block.
``

---

### Prompt 16

``text
# FINAL UNIFIED IMPLEMENTATION: POSITION SWAP & SPOTLIGHT CONTRAST FIX

We are making the definitive adjustments to the `#history-section` inside our `index.html` file. Please execute these two critical updates simultaneously to ensure the layout flow and user experience are completely perfect:

---

## 1. TIMELINE POSITION SWAP (FIRST TWO ITEMS)
To optimize our visual story flow, please swap the alignment and animation behavior of the first two chronological events exactly as follows:

*   **SUMMER 2023 (Move to LEFT Side)**:
    *   **Positioning**: This card must now sit strictly on the **LEFT** side of the center vertical timeline line (`md:w-[45%] md:mr-auto md:ml-0 md:text-right`). The right side of this row must remain completely empty space.
    *   **Styling & Animation**: Change its date header color to **Blue/Cyan** to match our left-side design rules. It must smoothly fade and fly in from the **LEFT** (`transform: translateX(-50px)`).
*   **NOVEMBER 30, 2023 (Move to RIGHT Side)**:
    *   **Positioning**: This card must now sit strictly on the **RIGHT** side of the center vertical timeline line (`md:w-[45%] md:ml-auto md:mr-0 md:text-left`). The left side of this row must remain completely empty space.
    *   **Styling & Animation**: Change its date header color to **Red/Pink** to match our right-side design rules. It must smoothly fade and fly in from the **RIGHT** (`transform: translateX(50px)`).

---

## 2. SPOTLIGHT & TEXT CONTRAST FIX (HIGH READABILITY)
The dark overlay over the bright background image makes the white body text highly readable by default. However, when our custom mouse **Spotlight effect** hovers over the text blocks, the background area becomes too bright, destroying the contrast and making the typography blend into the glare (lóa chữ/cháy sáng).

Please engineer a solution within your CSS and JavaScript to maintain perfect readability inside the illuminated spotlight zone:
*   **Option A (Mix-Blend-Mode)**: Apply `mix-blend-mode: overlay` or `mix-blend-mode: difference` on the spotlight layer or the card overlay text, forcing the typography to cleanly invert or darken against the bright light cone.
*   **Option B (Dynamic Hover Text Color)**: Ensure that when the spotlight passes through an event card, the body description text dynamically transitions to a deep high-contrast tone (e.g., pure black `#000000`, sharp neon cyan, or intense pink depending on the card's theme), making it instantly pop out.
*   **Translucent Glow**: Ensure the radial gradient mask of the spotlight behaves like a translucent glowing aura rather than an opaque white wash.

---

# FINAL TASK
Please compile and update the complete `index.html` file code. Merge these layout swaps and contrast optimizations flawlessly while keeping our working page loader, large descriptive text sizes, ghost background numbers, and cyclical scroll animations fully active. Output the entire updated source code in a single, copy-paste ready block.
``

---

### Prompt 17

``text
# CONTENT CORRECTION & RE-ENGINEERING: MAKERS FACILITATOR DEFINITION

We need to make an important content correction to the **February 7, 2025** milestone regarding the "Makers Facilitator". 

## 1. THE CORRECTION (Makers Facilitator Role)
- **The Misconception**: Do NOT refer to the Facilitator as a broad organizational board, a separate committee, or a physical area.
- **The Correct Definition**: In LHP Makers, **"Facilitator"** is a specific operational role/position. A Facilitator is an essential crew member responsible for **maintaining equipment, managing hardware inventory, logging materials, and directly supervising the operations within the *Makers Space*** to ensure a safe and productive engineering environment.
- **Updated Milestone Text for Feb 7, 2025**: *"Inception of the Makers Facilitator role—establishing a dedicated system of equipment keepers and supervisors tasked with safeguarding specialized tools, auditing component inventories, and overseeing operational security within the Makers Space."*

---

## 2. RETAIN ALL PREVIOUS CRITICAL UPDATES
Please ensure this text correction is compiled into the codebase while strictly retaining the following structural enhancements we just finalized:

- **The Initial Position Swap**: 
  - **Summer 2023** stays strictly on the **LEFT** side (`md:w-[45%] md:mr-auto md:ml-0 md:text-right`), features a **Blue/Cyan** date header, and flies in from the Left.
  - **November 30, 2023** stays strictly on the **RIGHT** side (`md:w-[45%] md:ml-auto md:mr-0 md:text-left`), features a **Red/Pink** date header, and flies in from the Right.
- **Spotlight Readability Fix**: Keep the `mix-blend-mode` or text-color contrast transition active so that when the mouse spotlight shines over any card, the white body text remains perfectly legible and doesn't get washed out by the glare.
- **Space Fillers**: Keep the massive, faint Ghost Years (`opacity-5` or `opacity-10`) and dashed horizontal tech lines filling up the empty side of each row with smooth scroll synchronization.

# TASK
Update the complete `index.html` file to correct the February 7, 2025 milestone description based on this specific Facilitator role definition. Keep all page loaders, typography scalings, and scrolling loops intact. Output the entire updated code in one single block.
``

---

### Prompt 18

``text
# UI/UX UPGRADE: CINEMATIC SCROLL ZOOM-IN EFFECT

I have observed the current timeline behavior in the video. While the fading and layout look solid, I want to elevate the user experience by adding a **Cinematic Zoom-In / Depth Progression effect** as the user scrolls both down and up. 

Please re-engineer the CSS and the `IntersectionObserver` script inside `index.html` to execute this specific transition:

## 1. THE CINEMATIC ZOOM & BLUR MECHANISM
- **Default/Hidden State**: When a card is outside the viewport (below the screen), it should be scaled down, slightly blurred, and invisible.
  - *CSS Code*: `opacity: 0; filter: blur(8px); transform: scale(0.85) translateX(var(--slide-offset)); transition: all 0.9s cubic-bezier(0.33, 1, 0.68, 1);`
  - *(Note: `--slide-offset` is `-50px` for left cards and `50px` for right cards to maintain the horizontal entry).*
- **Focused/Active State (`.active`)**: When the card centers into the focus zone of the viewport, it smoothly transitions to its full scale and perfect clarity.
  - *CSS Code*: `opacity: 1; filter: blur(0px); transform: scale(1) translateX(0);`
- **Scrolled-Past/Exit State**: As the user continues to scroll down and the card exits through the top of the viewport, it should feel like the user is moving *past* it into the screen. It should smoothly scale UP and fade away.
  - *CSS Code*: `opacity: 0; filter: blur(6px); transform: scale(1.15) translateY(-20px);`

## 2. REFINING THE INTERSECTION OBSERVER LOGIC
To make the zoom-in feel completely continuous and natural when scrolling both up and down, modify the entry and exit class handling:
```javascript
const observerOptions = {
  root: null,
  rootMargin: "-15% 0px -15% 0px", // Pushes the focus trigger zone perfectly to the center area
  threshold: 0.2
};

const timelineObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('active');
    } else {
      entry.target.classList.remove('active');
    }
  });
}, observerOptions);
``

---

### Prompt 19

``text
# UI/UX UPGRADE: CINEMATIC SCROLL ZOOM-IN EFFECT

I have observed the current timeline behavior in the video. While the fading and layout look solid, I want to elevate the user experience by adding a **Cinematic Zoom-In / Depth Progression effect** as the user scrolls both down and up. 

Please re-engineer the CSS and the `IntersectionObserver` script inside `index.html` to execute this specific transition:

## 1. THE CINEMATIC ZOOM & BLUR MECHANISM
- **Default/Hidden State**: When a card is outside the viewport (below the screen), it should be scaled down, slightly blurred, and invisible.
  - *CSS Code*: `opacity: 0; filter: blur(8px); transform: scale(0.85) translateX(var(--slide-offset)); transition: all 0.9s cubic-bezier(0.33, 1, 0.68, 1);`
  - *(Note: `--slide-offset` is `-50px` for left cards and `50px` for right cards to maintain the horizontal entry).*
- **Focused/Active State (`.active`)**: When the card centers into the focus zone of the viewport, it smoothly transitions to its full scale and perfect clarity.
  - *CSS Code*: `opacity: 1; filter: blur(0px); transform: scale(1) translateX(0);`
- **Scrolled-Past/Exit State**: As the user continues to scroll down and the card exits through the top of the viewport, it should feel like the user is moving *past* it into the screen. It should smoothly scale UP and fade away.
  - *CSS Code*: `opacity: 0; filter: blur(6px); transform: scale(1.15) translateY(-20px);`

## 2. REFINING THE INTERSECTION OBSERVER LOGIC
To make the zoom-in feel completely continuous and natural when scrolling both up and down, modify the entry and exit class handling:
```javascript
const observerOptions = {
  root: null,
  rootMargin: "-15% 0px -15% 0px", // Pushes the focus trigger zone perfectly to the center area
  threshold: 0.2
};

const timelineObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('active');
    } else {
      entry.target.classList.remove('active');
    }
  });
}, observerOptions);
``

---

### Prompt 20

``text
# NEW SUBPAGE IMPLEMENTATION: INTERACTIVE CURRICULUM MATRIX

Please generate a brand new, fully complete `curriculum.html` file for our MakersHub platform. The theme must strictly match our sci-fi, premium tech laboratory aesthetic (dark gray/black backgrounds, neon accents, high-contrast typography, and dynamic interactive elements).

Instead of a standard vertical list, architect this subpage as a **"RPG Skill Tree / Tech Upgrade Terminal"** using a beautifully balanced 2-column grid layout for our core masterclasses.

---

## 1. EXPANDED ACADEMIC CONTENT (Strictly Use This Copy)

### MODULE 01: 3D Printing Masterclass (v24.25)
- **Timeline / Meta**: January 2024 | Capacity: ~30 Units | Status: Validated / Deployed
- **Context**: The inaugural cohort, deployed in core strategic collaboration with the LHP Science Club. This rigorous syllabus introduced students to the core engineering fundamentals of additive manufacturing. Moving beyond mere mechanical operation, participants dissected slicing parameters, optimized polymer thermodynamics, and weaponized design thinking models to bridge the gap between abstract 2D vector schematics and physical, deployable engineering prototypes.
- **Acquired Core Vector Skills (Render as stylized badge tags)**:
  1. 3D Spatial Modeling via TinkerCAD
  2. Design Thinking & Rapid Prototyping
  3. Additive Manufacturing Optimization
  4. Vector Interpolation (2D Vector to 3D Mesh)
  5. Polymer Thermodynamics (PLA/PETG Properties)
  6. G-Code Calibration & Axis Mechanics

### MODULE 02: Electrical & Embedded Systems (v25.26)
- **Timeline / Meta**: October — December 2025 | Capacity: ~30 Units | Status: Validated / Deployed
- **Context**: The premiere Electrical Workshop designed natively by LHP Makers. This intensive engineering path integrated foundational circuit dynamics with modern firmware architecture. Students moved directly from passive component schematics to real-world embedded system engineering. Participants mastered analytical troubleshooting, integrated complex sensor arrays, and deployed programmatic logic loops to govern automated physical microcontrollers.
- **Acquired Core Vector Skills (Render as stylized badge tags)**:
  1. Microelectronics Architecture & Components
  2. Ohm's Law & Circuit Topology Analysis
  3. Firmware Architecture via Arduino IDE
  4. Signal Debugging & Hardware Troubleshooting
  5. Sensor Array Data Fusion
  6. Automated Prototype Implementation

---

## 2. UI/UX & TECHNICAL REQUIREMENTS

- **The Layout Grid**: Display these two courses side-by-side using an elegant Tailwind grid on desktop screens (`lg:grid-cols-2`).
- **Interactive Tech Cards**: Wrap each module inside a custom translucent glass card container (`backdrop-blur`).
  - **Module 01 (3D Printing)** must use **Neon Cyan/Blue** border accents (`border-cyan-500/20 hover:border-cyan-400/60`).
  - **Module 02 (Electrical)** must use **Neon Pink/Red** border accents (`border-pink-500/20 hover:border-pink-400/60`).
- **Spotlight & High Contrast Control**: Integrate a vanilla JavaScript mouse spotlight effect (radial-gradient aura overlay). Ensure that the spotlight remains a translucent tech glow that enhances the sci-fi borders, and apply `mix-blend-mode: plus-lighter` or a smart contrast rule to guarantee that the white text description never gets washed out or loses readability when illuminated.
- **Global Synergy Note**: Include a prominent bottom system notice indicating that all curriculum modules are structured to directly support active **ISEF & VISEF** research projects.

# TASK
Deliver the complete, standalone `curriculum.html` source code in a single code block. Ensure it includes the Tailwind CDN link, embedded high-end styling, refined typography, and active JavaScript for the spotlight interaction. Do not leave placeholders or truncated code.
``

---

### Prompt 21

``text
just put it in the index file
``

---

### Prompt 22

``text
# MAJOR SYSTEM INTEGRATION: DIRECT CURRICULUM SECTION INJECTION (INDEX.HTML)

Do NOT create a separate file. You must integrate the **Academic Curriculum Matrix** directly into our main **`index.html`** file as a brand new, highly visible section (`<section id="curriculum-section">`) located immediately after the history timeline section.

We are completely redesigning the curriculum layout for maximum visual impact, structural aesthetics, and high-tech premium dashboard styling. We are also integrating actual course images using specific filenames already imported.

---

## 1. THE LAYOUT ARCHITECTURE (Tech Viewport / CCTV Split Style)
- **Grid Structure**: On desktop screens (`lg:grid-cols-2`), display the two masterclasses side-by-side. 
- **Internal Card Split**: Inside EACH course card, use a grid split (`md:grid md:grid-cols-12 md:gap-6`):
  - **Text & Skills Column (6 Columns)**: Houses the metadata, expanded academic description, and the tech badge tags.
  - **Cinematic Image Stream Column (6 Columns)**: Displays the actual course photos inside a stylized cybernetic viewport frame.

## 2. STRICT IMAGE SPECIFICATIONS & OVERLAYS
You must hard-code the actual image assets into the structure. Implement a grid or flex stack of photos within the image column using these exact naming conventions:

### For MODULE 01: 3D Printing Masterclass (v24.25)
- **Image Assets**: Use `src="3d1.jpg"` and `src="3d2.jpg"` (arranged beautifully, e.g., a dominant image or a split dual-stack).
- **Tech Overlay**: Add a small, absolute, flashing neon cyan text tag at the top corner of the frame: `[ MONITOR://CAM_3DP_01 ]`.
- **Styling**: Give the image container a subtle neon cyan shadow glow. Images must have a technical overlay tint (`saturate-70 contrast-110`) that smoothly shifts to full rich color and scales up (`scale-[1.03]`) when the parent card is hovered.

### For MODULE 02: Electrical & Embedded Systems (v25.26)
- **Image Assets**: Use `src="ew1.jpg"` and `src="ew2.jpg"` (arranged beautifully inside the viewport frame).
- **Tech Overlay**: Add a small, absolute, flashing neon pink/red text tag at the top corner of the frame: `[ MONITOR://CAM_EE_02 ]`.
- **Styling**: Give the image container a subtle neon pink shadow glow. Images must utilize the same responsive hover filters and zoom mechanics.

---

## 3. EXPANDED CONTENT COPY (DO NOT ABBREVIATE)

- **3D Printing Context**: *"The inaugural cohort, deployed in core strategic collaboration with the LHP Science Club. This rigorous syllabus introduced students to the core engineering fundamentals of additive manufacturing. Moving beyond mere mechanical operation, participants dissected slicing parameters, optimized polymer thermodynamics, and weaponized design thinking models to bridge the gap between abstract 2D vector schematics and physical, deployable engineering prototypes."*
- **3D Skills (Render as Cyan Badge Tags)**: `3D Spatial Modeling via TinkerCAD`, `Design Thinking & Rapid Prototyping`, `Additive Manufacturing Optimization`, `Vector Interpolation (2D Vector to 3D Mesh)`, `Polymer Thermodynamics (PLA/PETG Properties)`, `G-Code Calibration & Axis Mechanics`.

- **Electrical Context**: *"The premiere Electrical Workshop designed natively by LHP Makers. This intensive engineering path integrated foundational circuit dynamics with modern firmware architecture. Students moved directly from passive component schematics to real-world embedded system engineering. Participants mastered analytical troubleshooting, integrated complex sensor arrays, and deployed programmatic logic loops to govern automated physical microcontrollers."*
- **Electrical Skills (Render as Pink/Red Badge Tags)**: `Microelectronics Architecture & Components`, `Ohm's Law & Circuit Topology Analysis`, `Firmware Architecture via Arduino IDE`, `Signal Debugging & Hardware Troubleshooting`, `Sensor Array Data Fusion`, `Automated Prototype Implementation`.

---

## 4. SPOTLIGHT INTEGRATION & CONTRAST SAFETY
The new `#curriculum-section` must fully adapt to our existing global mouse spotlight tracking code. The white body text and skill badges must maintain high-contrast rules (`mix-blend-mode: plus-lighter` or specific text hover color transitions) so that the content remains 100% readable and never gets washed out by the flashlight's radial gradient glow.

# FINAL TASK
Please refactor and output the COMPLETE, fully unified `index.html` file code. Merge this advanced, jaw-dropping Curriculum Section seamlessly below the History Section. Keep the page loader, scaled typography, giant ghost background years, and scroll-driven zoom loop active across the entire page. Output the code in one single block.
``

---

### Prompt 23

``text
change Tech upgrade terminal to OUR COURSES
``

---

### Prompt 24

``text
delete this "System Build: v25.26

Status: Online" in the curriculum
``

---

### Prompt 25

``text
# HYPER-DETAILED LIBRARY UPGRADE: AUTHOR ATTRIBUTION & COMPETITION METADATA

Please perform a comprehensive update to the `#library-hub` section inside `index.html`. You must replace the existing project text with the hyper-detailed, fully attributed research database below. 

Every single project must explicitly display its **Author(s)**, **Competition/Context**, and the rigorous **What/How/Results** technical breakdown. Maintain the 2-column layout (Left: Makers Assistant Terminal, Right: Dynamic Research Matrix with category tabs).

---

## 1. EXTENDED RESEARCH DATASET (DO NOT OMIT ANY DETAILS)

### [Category: Robotics & Autonomous Systems]

#### 1. Quadruped Robot Model (Prototype 2)
* **Author / Researcher**: Le Minh Duc (Founder of LHP Makers)
* **Competition / Context**: REGENERON ISEF 2023 (International Science and Engineering Fair)
* **What (Objectives)**: A bio-inspired quadruped robot engineered specifically to navigate highly challenging, unpredictable muddy and mountainous terrains. The system integrates a custom 4-DOF MK2 robotic arm optimized for precision object retrieval during search and rescue operations.
* **How (Engineering & Methods)**: Investigated the biological bone structures of dogs and platypuses to optimize CAD leg kinematics and foot pad mechanics in Onshape; deployed Robot Operating System (ROS) on a Raspberry Pi 4 acting as the primary central processing unit to execute complex sensor fusion combining real-time RTK-GPS localization, IMU telemetry, and computer vision object-tracking nodes.
* **Results (Achievements)**: Honored with a prestigious Special Prize at the REGENERON ISEF 2023 global finals, validating an innovative platypus-inspired mud-traversing foot pad design that drastically reduces locomotion sinkage in fluid substrates.

#### 2. Quadruped Robot Model (Prototype 1)
* **Author / Researcher**: Le Minh Duc (Founder of LHP Makers)
* **Competition / Context**: LHP Makers Internal Development / Engineering Design Process (EDP) Foundations
* **What (Objectives)**: An early-stage autonomous four-legged robotic mobile platform optimized for structural fire rescue simulations and high-risk environmental monitoring.
* **How (Engineering & Methods)**: Formulated early structural CAD chassis blueprints modeled in Tinkercad; calculated multi-joint kinematics profiles and programmed dynamic locomotion gaits (crawling and trotting) utilizing Arduino microcontrollers; hand-soldered high-current power distribution boards to prevent voltage sags during servo stress.
* **Results (Achievements)**: Successfully executed robust, stable trotting gaits across flat obstacle-ridden surfaces and demonstrated basic localized target identification using on-board computer vision feedback arrays.

#### 3. Automated Drone Battery Swapping Station (Prototype 2)
* **Author / Researcher**: Le Minh Duc (Founder of LHP Makers)
* **Competition / Context**: VISEF 2023 (Vietnam National Science and Engineering Fair)
* **What (Objectives)**: A high-rigidity, ultra-scalable industrial-grade automated Cartesian mechanism engineered to eliminate commercial drone charging downtime entirely by swapping depleted battery packs autonomously.
* **How (Engineering & Methods)**: Implemented high-precision stepper motor drive arrays for Cartesian X-Y-Z motion tracking; expanded the dynamic landing pad infrastructure; designed, routed, and fabricated multi-layer custom electrical control cabinet PCBs using EasyEDA, establishing robust serial communication via UART protocols.
* **Results (Achievements)**: Awarded Second Place (2nd Prize) at the Vietnam National Science and Engineering Fair (VISEF); achieved an industry-competitive 55-second automated swapping cycle while completing over 100 continuous cycles without requiring structural recalibration.

#### 4. Automated Drone Battery Swapping Station (Prototype 1)
* **Author / Researcher**: Le Minh Duc (Founder of LHP Makers)
* **Competition / Context**: Personal Research Initiative / Early Proof-of-Concept
* **What (Objectives)**: The original foundational proof-of-concept automated battery replacement station targeted at minimizing long-range multirotor drone operational limits.
* **How (Engineering & Methods)**: Engineered a customized SCARA configuration robotic arm mechanism featuring a heavy-duty Z-axis electromagnetic end-effector; developed a physical 4-pusher self-correcting mechanical landing grid; modeled circuit topologies entirely on breadboards with complex wire harnesses in Tinkercad.
* **Results (Achievements)**: Achieved a validated, stable 3-minute fully automated battery extraction and substitution loop utilizing a customized mechanical pack clamping design.

#### 5. Computer Vision Battery Defect Detection & Sorting System
* **Author / Researcher**: Le Minh Duc (Co-authored during Industrial Internship)
* **Competition / Context**: JAKA Robotics Corporate Internship Project & Technology Exhibition
* **What (Objectives)**: An industrial high-speed computer vision inspection system tasked with detecting micro-defects in commercial cells and classifying them into dynamic sorting trays.
* **How (Engineering & Methods)**: Captured, curated, and annotated a specialized custom dataset of over 9V cell manufacturing anomalies; trained a specialized YOLOv8 convolutional neural network; calibrated high-frame-rate industrial dual cameras using checkerboards and ArUco spatial telemetry tags to interface directly with JAKA robotic arm manipulation APIs.
* **Results (Achievements)**: Deployed and operated continuously without failure under volatile exhibition lighting environments, demonstrating advanced dual-arm spatial collision-avoidance collaboration.

---

### [Category: Aerospace & Mechanical Systems]

#### 6. "Sparrow" Remote-Controlled Airplane
* **Author / Researcher**: Le Minh Duc (Team Collaboration)
* **Competition / Context**: JHU DBF (Johns Hopkins University Design/Build/Fly Group Project)
* **What (Objectives)**: A high-efficiency, ultra-lightweight entry-level remote-controlled aircraft optimized for sustained aerodynamics at minimal manufacturing cost.
* **How (Engineering & Methods)**: Modeled complex aerodynamic wing ribs, foils, and control surfaces using Onshape CAD; precision laser-cut a hybrid structural airframe consisting of premium balsa wood and carbon fiber reinforcement spars; hand-ironed outer wing surfaces with high-tension Monokote skin layers.
* **Results (Achievements)**: Sustained perfectly stable, controlled flight over a continuous 15-minute testing window within a 500-meter operating radius in Baltimore, Maryland.

#### 7. Remote-Controlled Aerial Videography Airplane
* **Author / Researcher**: Le Minh Duc (Personal Project)
* **Competition / Context**: Community Field Testing & Aero-Structure Exploration
* **What (Objectives)**: A custom-built heavy-lift RC aircraft designed to optimize wing and tail stabilizing parameters specifically for smooth, vibration-free aerial photography feeds.
* **How (Engineering & Methods)**: Generated analog mechanical hand-sketches to compute airframe balance; hand-cut specialized high-density foam wing cores; mapped and soldered on-board telemetry electronics, ESC modules, and heavy-duty power distribution blocks.
* **Results (Achievements)**: Achieved exceptional aerodynamic lift and pitch stability, recording crystal-clear cinematic aerial footage during field testing in Cu Chi, Vietnam.

#### 8. Mechanical Glider Launcher Vehicle
* **Author / Researcher**: Le Minh Duc (Team Collaboration)
* **Competition / Context**: JHU MechE Freshman Design Competition (Johns Hopkins University)
* **What (Objectives)**: A purely mechanical, unpowered vehicle engineered to harvest potential kinetic energy while descending a structured ramp to launch a glider over a 6-foot defensive barrier.
* **How (Engineering & Methods)**: Modeled the critical release and trigger mechanisms in Solidworks; laser-cut high-strength acrylic structural side-panels; machined high-tolerance linear tracking rails and chassis chassis components utilizing industrial bandsaws and drill presses.
* **Results (Achievements)**: Won 1st Place in the JHU Mechanical Engineering Freshman Competition by consistently launching the glider over the obstacle across a highly accurate 40-foot parabolic trajectory.

---

### [Category: Digital Systems & IoT Automation]

#### 9. Rubik's Cube Third-Level Hardwired Logic Solver
* **Author / Researcher**: Tran Cao Cap (Core Member / Technology Officer of LHP Makers)
* **Competition / Context**: Digital Systems Final Project & Academic Exhibition
* **What (Objectives)**: A complex, fully hardware-implemented mathematical logic state machine using discrete 7400-series chips to execute a multi-step Rubik's Cube third-layer solution algorithm without any microprocessor code.
* **How (Engineering & Methods)**: Applied extensive Karnaugh mapping, truth tables, and Boolean algebra reduction techniques to synthesize combinational logic; simulated and validated circuits inside Logisim; hand-assembled physical flip-flops and logic gates inside a custom laser-cut acrylic and 3D-printed structure.
* **Results (Achievements)**: Awarded a legendary extra-credit score of 105/100 for academic excellence; successfully solved 100% of all possible third-level state variations while detecting and flagging single-bit physical switch errors.

#### 10. "Poltergeist" Interactive Magnetic Arcade Table
* **Author / Researcher**: Tran Cao Cap (Team Collaboration)
* **Competition / Context**: JHU MechE Freshman Lab II Public Exhibition
* **What (Objectives)**: A cinema-themed public interactive mechanical arcade machine featuring physical game pieces that move autonomously across a sealed tabletop surface.
* **How (Engineering & Methods)**: Modeled critical linkages and structural mounts in Solidworks; engineered a custom dual-axis H-belt magnetic Cartesian drive array hidden completely beneath the table surface; wired and programmed comprehensive Arduino automation logic interfaces to capture responsive analog joystick inputs.
* **Results (Achievements)**: Emerged as a premier attraction during the JHU Freshman Lab exhibition, engaging over 30 active consecutive players during a 1-hour window and receiving high public design praise.

#### 11. Automated Smart Greenhouse Telemetry System
* **Author / Researcher**: Tran Cao Cap (Team Leader)
* **Competition / Context**: PIFKID 2024 Final Competition
* **What (Objectives)**: An automated agricultural enclosure managed via a dynamic unified web interface, designed to optimize micro-climates through continuous telemetry logging and automated climate actuators.
* **How (Engineering & Methods)**: Designed custom single-layer printed circuit boards (PCBs) via EasyEDA; manually etched copper clads using advanced chemical toner transfer methods; integrated multiple digital sensor arrays for automation and logged real-time telemetry over the ERa IoT cloud platform.
* **Results (Achievements)**: Secured 2nd Runner-Up in the national PIFKID Finals; the hardware and cloud backend operated flawlessly across multiple intensive rounds of presentation.

#### 12. Modular Scalable Smart Home System
* **Author / Researcher**: Tran Cao Cap (Personal Research Initiative)
* **Competition / Context**: Advanced IoT Prototyping & Home Automation Engineering
* **What (Objectives)**: An affordable, highly scalable residential automation prototype designed to allow plug-and-play sensory module expansion and native smart ecosystem voice integration.
* **How (Engineering & Methods)**: Developed initial high-density wire-mesh topologies on breadboards; upgraded system architecture using custom-routed PCBs featuring PCF8575 I/O expanders communicating via I2C bus protocols; configured custom Webhooks linking the ERa IoT platform to Google Assistant through the IFTTT engine.
* **Results (Achievements)**: Built a fully operational, modular system capable of cascading secondary sensor nodes seamlessly via external onboard I2C terminal pins, achieving instantaneous voice-command execution.

---

## 2. INTEGRATION TECHNICAL SPECIFICATIONS
- **Makers Assistant Context Update**: Ensure the JavaScript chat logic embeds this exact text dataset. When a user chats with `MAKERS_ASSISTANT // V1.0`, it must draw answers directly from these detailed profiles, referencing authors (Le Minh Duc or Tran Cao Cap) and their specific competitions (ISEF, VISEF, PIFKID, JHU).
- **Spotlight & CSS Interaction**: Ensure the category tabs, text blocks, author tags, and competition labels utilize the translucent contrast properties so that the mouse flashlight spotlight never washes out the content.

# FINAL TASK
Please compile and update the complete `index.html` source code. Inject this hyper-detailed research database with precise author and competition metadata. Ensure the entire timeline, page loader, and scroll animations remain 100% functional. Output the code in one single block.
``

---

### Prompt 26

``text
# TARGETED UPGRADE: REFACTOR "LIBRARY" SUBPAGE & INTEGRATE "MAKERS ASSISTANT" IN INDEX.HTML

Do NOT rewrite or alter the main structure, navigation, or other subpages of the website. Focus exclusively on locating the **Library subpage section** (e.g., `<div id="library">`, `<section id="library">`, or the subpage container managed by your router/tabs) inside `index.html` and perform a total architectural rewrite.

---

## 1. REBRAND THE AI SYSTEM TO "MAKERS ASSISTANT"
Within the Library subpage's chat/AI element, completely remove all references to "LLaMA 3" or generic "AI Bot". Rebrand the entire component to **Makers Assistant** (Stylized in UI: `MAKERS_ASSISTANT // CORE_v1.0`).
- Update the system's initialization/welcome message text to:
  *"System Active. Welcome to the LHP Makers Technical Archives. I am the Makers Assistant, synchronized with the engineering datasets of our lead researchers. Query me regarding our hardware schematics, firmware architectures, or competition frameworks."*

---

## 2. REFACTOR THE LIBRARY SUBPAGE LAYOUT (Central Lab Intelligence Hub)
Reconstruct the inner HTML structure of the Library subpage into a premium, hyper-aesthetic 2-column dashboard layout using Tailwind CSS (`grid grid-cols-1 lg:grid-cols-12 gap-8 items-start`):

### COLUMN A: The AI Terminal Interface (Takes 5 Columns: `lg:col-span-5`)
- Build a dedicated, translucent cybernetic chat container with sharp glowing borders matching the site's tech theme.
- Add a top header bar featuring a pulsing green/cyan connection dot: `[ HARDWARE_NODE: ONLINE ]` accompanied by the title `Makers Assistant`.
- Include a scrollable window for conversation history and an input panel with a futuristic terminal input style.

### COLUMN B: The Hyper-Detailed Research Matrix (Takes 7 Columns: `lg:col-span-7`)
Instead of simple cards, implement a dynamic accordion or categorized tab system (`Robotics & Autonomous Systems`, `Aerospace & Mechanical`, `Digital Systems & IoT`) to house the following 12 extended engineering projects. Every project entry MUST explicitly render its **Author**, **Competition/Context**, and the **What / How / Results** technical breakdown:

#### [Tab 1: Robotics & Autonomous Systems]
1. **Quadruped Robot Model (Prototype 2)**
   - **Author**: Le Minh Duc (Founder)
   - **Competition/Context**: REGENERON ISEF 2023 (International Science and Engineering Fair)
   - **What**: A bio-inspired quadruped robot engineered to navigate volatile muddy and mountainous terrains, incorporating a custom 4-DOF MK2 robotic arm for precision object retrieval.
   - **How**: Analyzed dog and platypus skeletal structures for CAD leg and foot pad optimization in Onshape; deployed Robot Operating System (ROS) nodes on a Raspberry Pi 4 for real-time RTK-GPS localization, IMU telemetry, and computer vision object tracking.
   - **Results**: Awarded a Special Prize at REGENERON ISEF 2023, validating an innovative platypus-inspired foot design that limits sinkage in fluid substrates.

2. **Quadruped Robot Model (Prototype 1)**
   - **Author**: Le Minh Duc (Founder)
   - **Competition/Context**: LHP Makers Internal R&D / Engineering Design Process (EDP) Foundations
   - **What**: An early-stage autonomous four-legged robotic mobile platform optimized for structural fire rescue simulations and high-risk environment tracking.
   - **How**: Modeled early structural chassis blueprints in Tinkercad; programmed multi-joint kinematics profiles and locomotion gaits (crawling/trotting) via Arduino; hand-soldered high-current power distribution blocks.
   - **Results**: Executed stable trotting gaits across flat obstacle-ridden surfaces and demonstrated target identification using onboard computer vision feedback arrays.

3. **Automated Drone Battery Swapping Station (Prototype 2)**
   - **Author**: Le Minh Duc (Founder)
   - **Competition/Context**: VISEF 2023 (Vietnam National Science and Engineering Fair)
   - **What**: A high-rigidity, scalable industrial-grade automated Cartesian mechanism engineered to eliminate multirotor drone charging downtime by swapping depleted battery packs autonomously.
   - **How**: Implemented high-precision stepper motor drive arrays for Cartesian X-Y-Z motion tracking; expanded the landing pad infrastructure; designed and fabricated multi-layer custom electrical control cabinet PCBs using EasyEDA with UART serial communication.
   - **Results**: Won Second Prize at the Vietnam National Science and Engineering Fair (VISEF); achieved an efficient 55-second automated swapping cycle, completing over 100 continuous cycles without recalibration.

4. **Automated Drone Battery Swapping Station (Prototype 1)**
   - **Author**: Le Minh Duc (Founder)
   - **Competition/Context**: Personal Research Initiative / Early Proof-of-Concept
   - **What**: Original proof-of-concept automated battery replacement station targeted at minimizing long-range multirotor drone operational limits.
   - **How**: Engineered a custom SCARA configuration robotic arm mechanism featuring a heavy-duty Z-axis electromagnetic end-effector; developed a physical 4-pusher self-correcting mechanical landing grid; modeled circuit topologies entirely on breadboards with complex wire harnesses in Tinkercad.
   - **Results**: Achieved a validated, stable 3-minute fully automated battery extraction and substitution loop utilizing a customized mechanical pack clamping design.

5. **Computer Vision Battery Defect Detection & Sorting System**
   - **Author**: Le Minh Duc (Co-authored during Industrial Internship)
   - **Competition/Context**: JAKA Robotics Corporate Internship Project & Technology Exhibition
   - **What**: Industrial high-speed computer vision inspection system tasked with detecting micro-defects in commercial cells and classifying them into dynamic sorting trays.
   - **How**: Captured, curated, and annotated a specialized custom dataset of over 9V cell manufacturing anomalies; trained a specialized YOLOv8 convolutional neural network; calibrated high-frame-rate industrial dual cameras using checkerboards and ArUco spatial telemetry tags to interface directly with JAKA robotic arm manipulation APIs.
   - **Results**: Deployed and operated continuously without failure under volatile exhibition lighting environments, demonstrating advanced dual-arm spatial collision-avoidance collaboration.

#### [Tab 2: Aerospace & Mechanical Systems]
6. **"Sparrow" Remote-Controlled Airplane**
   - **Author**: Le Minh Duc (Team Collaboration)
   - **Competition/Context**: JHU DBF (Johns Hopkins University Design/Build/Fly Group Project)
   - **What**: A high-efficiency, ultra-lightweight entry-level remote-controlled aircraft optimized for sustained aerodynamics at minimal manufacturing cost.
   - **How**: Modeled complex aerodynamic wing ribs, foils, and control surfaces using Onshape CAD; precision laser-cut a hybrid structural airframe consisting of premium balsa wood and carbon fiber reinforcement spars; hand-ironed outer wing surfaces with high-tension Monokote skin layers.
   - **Results**: Sustained perfectly stable, controlled flight over a continuous 15-minute testing window within a 500-meter operating radius in Baltimore, Maryland.

7. **Remote-Controlled Aerial Videography Airplane**
   - **Author**: Le Minh Duc (Personal Project)
   - **Competition/Context**: Community Field Testing & Aero-Structure Exploration
   - **What**: A custom-built heavy-lift RC aircraft designed to optimize wing and tail stabilizing parameters specifically for smooth, vibration-free aerial photography feeds.
   - **How**: Generated analog mechanical hand-sketches to compute airframe balance; hand-cut specialized high-density foam wing cores; mapped and soldered on-board telemetry electronics, ESC modules, and heavy-duty power distribution blocks.
   - **Results**: Achieved exceptional aerodynamic lift and pitch stability, recording crystal-clear cinematic aerial footage during field testing in Cu Chi, Vietnam.

8. **Mechanical Glider Launcher Vehicle**
   - **Author**: Le Minh Duc (Team Collaboration)
   - **Competition/Context**: JHU MechE Freshman Design Competition (Johns Hopkins University)
   - **What**: A purely mechanical, unpowered vehicle engineered to harvest potential kinetic energy while descending a structured ramp to launch a glider over a 6-foot defensive barrier.
   - **How**: Modeled the critical release and trigger mechanisms in Solidworks; laser-cut high-strength acrylic structural side-panels; machined high-tolerance linear tracking rails and chassis chassis components utilizing industrial bandsaws and drill presses.
   - **Results**: Won 1st Place in the JHU Mechanical Engineering Freshman Competition by consistently launching the glider over the obstacle across a highly accurate 40-foot parabolic trajectory.

#### [Tab 3: Digital Systems & IoT Automation]
9. **Rubik's Cube Third-Level Hardwired Logic Solver**
   - **Author**: Tran Cao Cap (Core Member / Technology Officer)
   - **Competition/Context**: Digital Systems Final Project & Academic Exhibition
   - **What**: A complex, fully hardware-implemented mathematical logic state machine using discrete 7400-series chips to execute a multi-step Rubik's Cube third-layer solution algorithm without any microprocessor code.
   - **How**: Applied extensive Karnaugh mapping, truth tables, and Boolean algebra reduction techniques to synthesize combinational logic; simulated and validated circuits inside Logisim; hand-assembled physical flip-flops and logic gates inside a custom laser-cut acrylic and 3D-printed structure.
   - **Results**: Awarded a legendary extra-credit score of 105/100 for academic excellence; successfully solved 100% of all possible third-level state variations while detecting and flagging single-bit physical switch errors.

10. **"Poltergeist" Interactive Magnetic Arcade Table**
    - **Author**: Tran Cao Cap (Team Collaboration)
    - **Competition/Context**: JHU MechE Freshman Lab II Public Exhibition
    - **What**: A cinema-themed public interactive mechanical arcade machine featuring physical game pieces that move autonomously across a sealed tabletop surface.
    - **How**: Modeled critical linkages and structural mounts in Solidworks; engineered a custom dual-axis H-belt magnetic Cartesian drive array hidden completely beneath the table surface; wired and programmed comprehensive Arduino automation logic interfaces to capture responsive analog joystick inputs.
    - **Results**: Emerged as a premier attraction during the JHU Freshman Lab exhibition, engaging over 30 active consecutive players during a 1-hour window and receiving high public design praise.

11. **Automated Smart Greenhouse Telemetry System**
    - **Author**: Tran Cao Cap (Team Leader)
    - **Competition/Context**: PIFKID 2024 Final Competition
    - **What**: An automated agricultural enclosure managed via a dynamic unified web interface, designed to optimize micro-climates through continuous telemetry logging and automated climate actuators.
    - **How**: Designed custom single-layer printed circuit boards (PCBs) via EasyEDA; manually etched copper clads using advanced chemical toner transfer methods; integrated multiple digital sensor arrays for automation and logged real-time telemetry over the ERa IoT cloud platform.
    - **Results**: Secured 2nd Runner-Up in the national PIFKID Finals; the hardware and cloud backend operated flawlessly across multiple intensive rounds of presentation.

12. **Modular Scalable Smart Home System**
    - **Author**: Tran Cao Cap (Personal Research Initiative)
    - **Competition/Context**: Advanced IoT Prototyping & Home Automation Engineering
    - **What**: An affordable, highly scalable residential automation prototype designed to allow plug-and-play sensory module expansion and native smart ecosystem voice integration.
    - **How**: Developed initial high-density wire-mesh topologies on breadboards; upgraded system architecture using custom-routed PCBs featuring PCF8575 I/O expanders communicating via I2C bus protocols; configured custom Webhooks linking the ERa IoT platform to Google Assistant through the IFTTT engine.
    - **Results**: Built a fully operational, modular system capable of cascading secondary sensor nodes seamlessly via external onboard I2C terminal pins, achieving instantaneous voice-command execution.

---

## 3. COMPATIBILITY & FLASHLIGHT HOVER INTEGRATION
- Ensure the JavaScript dataset backing the chat simulation is fully populated with these new metrics so the **Makers Assistant** can seamlessly contextualize answers about Le Minh Duc's or Tran Cao Cap's work when asked.
- Apply high-contrast text and border treatments so the custom radial mouse-flashlight overlay smoothly illuminates the text, maintaining 100% readability.

# WORKFLOW TARGET
Locate the specific Library section placeholder inside your existing code and drop this structure in. Provide the COMPLETE, fully revised code block for `index.html` ensuring all tags mesh flawlessly.
``

---

### Prompt 27

``text
# TÀI LIỆU TỔNG HỢP TRI THỨC KỸ THUẬT VÀ KHẢO SÁT CUỘC THI KHOA HỌC KỸ THUẬT (ISEF/VISEF)
**MÃ TÀI LIỆU:** `MAKERS_MASTER_KNOWLEDGE_BASE_2026`[cite: 1]
**MỤC ĐÍCH:** CƠ SỞ DỮ LIỆU ĐÀO TẠO TOÀN DIỆN CHO MÔ HÌNH TRỢ LÝ THÔNG MINH (AI LEARNING DATASET)[cite: 1]

---

## CHƯƠNG I: CƠ SỞ DỮ LIỆU CHI TIẾT VỀ 12 ĐỀ TÀI NGHIÊN CỨU TRONG MAKERS PORTFOLIO

### PHÂN HỆ 1: ROBOTICS & CÁC HỆ THỐNG TỰ HÀNH (ROBOTICS & AUTONOMOUS SYSTEMS)

#### 1. Mô hình Robot bốn chân - Phiên bản 2 (Quadruped Robot Model - Prototype 2)
* **Tác giả nghiên cứu:** Lê Minh Đức (Người sáng lập CLB Makers).
* **Kỳ thi / Bối cảnh tham gia:** Cuộc thi Khoa học Kỹ thuật Quốc tế REGENERON ISEF 2023.
* **Mục tiêu công nghệ (What):** Thiết kế và chế tạo một robot bốn chân mô phỏng sinh học có khả năng di chuyển linh hoạt, vượt qua các địa hình bùn lầy sâu và vùng núi hiểm trở phức tạp. Hệ thống tích hợp một cánh tay robot MK2 với 4 bậc tự do (4-DOF) để thực hiện chính xác các nhiệm vụ gắp nhả vật thể trong kịch bản cứu hộ cứu nạn.
* **Phương pháp kỹ thuật (How):** Nghiên cứu sâu cấu trúc xương và cơ chế vận động của chó và thú mỏ vịt để tối ưu hóa động học chân và cơ cấu đệm bàn chân trên phần mềm CAD Onshape. Hệ thống điều khiển trung tâm sử dụng máy tính nhúng Raspberry Pi 4 chạy hệ điều hành Robot (ROS) để thực hiện xử lý đồng thời (Sensor Fusion) các luồng dữ liệu từ định vị vệ tinh RTK-GPS, cảm biến quán tính IMU và các node nhận diện vật thể bằng camera thông minh (Computer Vision).
* **Kết quả đạt được (Results):** Xuất sắc giành Giải đặc biệt (Special Prize) tại vòng chung kết toàn cầu cuộc thi REGENERON ISEF 2023. Cơ cấu bàn chân mô phỏng thú mỏ vịt được hội đồng khoa học quốc tế đánh giá cao nhờ khả năng giảm tối đa áp lực bề mặt và chống lún hiệu quả khi di chuyển trong môi trường chất lưu/bùn loãng.

#### 2. Mô hình Robot bốn chân - Phiên bản 1 (Quadruped Robot Model - Prototype 1)
* **Tác giả nghiên cứu:** Lê Minh Đức (Người sáng lập CLB Makers).
* **Kỳ thi / Bối cảnh tham gia:** Dự án Nghiên cứu & Phát triển Nội bộ CLB Makers / Ứng dụng quy trình thiết kế kỹ thuật (EDP).
* **Mục tiêu công nghệ (What):** Xây dựng nền tảng robot di động bốn chân tự hành giai đoạn đầu, phục vụ cho mục đích mô phỏng cứu hỏa trong các tòa nhà đổ nát và giám sát các môi trường có nồng độ khí độc cao độc hại cho con người.
* **Phương pháp kỹ thuật (How):** Thiết kế bản vẽ cấu trúc khung vỏ và khớp nối cơ khí (CAD) bằng công cụ phần mềm Tinkercad. Tính toán ma trận động học ngược cho các khớp servo và lập trình các dáng đi căn bản (crawl gait - đi bò, trot gait - đi kiệu) sử dụng vi điều khiển Arduino. Thiết kế và tự tay hàn mạch phân phối nguồn dòng cao nhằm triệt tiêu hiện tượng sụt áp hệ thống khi các động cơ servo chịu tải nặng đồng thời.
* **Kết quả đạt được (Results):** Robot vận hành ổn định, thực hiện trơn tru các bước di chuyển kiệu chéo chân trên bề mặt phẳng có chướng ngại vật nhỏ, đồng thời thử nghiệm thành công khả năng phản hồi tọa độ mục tiêu thông qua dữ liệu hình ảnh từ camera góc rộng.

#### 3. Trạm tự động thay pin cho thiết bị bay không người lái - Phiên bản 2 (Automated Drone Battery Swapping Station - Prototype 2)
* **Tác giả nghiên cứu:** Lê Minh Đức (Người sáng lập CLB Makers).
* **Kỳ thi / Bối cảnh tham gia:** Cuộc thi Khoa học Kỹ thuật cấp Quốc gia - VISEF 2023.
* **Mục tiêu công nghệ (What):** Chế tạo một hệ thống trạm cơ khí chính xác dạng khung tọa độ Decartes (Cartesian) có độ cứng vững cao, cho phép tự động rút và thay thế các pack pin cạn của drone thương mại mà không cần sự can thiệp của con người, giải quyết triệt để bài toán giới hạn thời gian bay của drone.
* **Phương pháp kỹ thuật (How):** Sử dụng hệ thống động cơ bước (Stepper Motor) dòng tải cao kết hợp vitme bi và dây đai răng để điều khiển chuyển động 3 trục X-Y-Z. Mở rộng cấu trúc bệ hạ cánh thông minh; tự thiết kế mạch in (PCB) nhiều lớp cho tủ điều khiển điện bằng phần mềm EasyEDA, thiết lập cấu trúc truyền thông nối tiếp UART chống nhiễu giữa khối điều khiển trạm và module giám sát drone.
* **Kết quả đạt được (Results):** Xuất sắc đạt Giải Nhì tại Cuộc thi Khoa học Kỹ thuật cấp Quốc gia (VISEF). Trạm tối ưu hóa chu kỳ thay pin xuống chỉ còn 55 giây và vận hành liên tục hơn 100 chu kỳ thử nghiệm mà không xảy ra sai lệch cơ khí hoặc lỗi định vị tọa độ.

#### 4. Trạm tự động thay pin cho thiết bị bay không người lái - Phiên bản 1 (Automated Drone Battery Swapping Station - Prototype 1)
* **Tác giả nghiên cứu:** Lê Minh Đức (Người sáng lập CLB Makers).
* **Kỳ thi / Bối cảnh tham gia:** Nghiên cứu Độc lập cá nhân / Thử nghiệm chứng minh ý tưởng (Proof of Concept).
* **Mục tiêu công nghệ (What):** Xây dựng mô hình sơ khai chứng minh tính khả thi của việc thay thế cơ học các thỏi pin cho drone đa trục để tối ưu hiệu suất vận hành tuyến tính đường dài.
* **Phương pháp kỹ thuật (How):** Thiết kế một cánh tay robot theo cấu hình SCARA tích hợp cơ cấu chấp hành cuối (End-effector) bằng nam châm điện dòng lớn trên trục Z để nhấc pin. Phát triển hệ thống bệ hạ cánh cơ khí sử dụng 4 thanh đẩy lò xo tự căn tâm vị trí vật lý của drone. Toàn bộ topo mạch điện được mô phỏng hệ thống dây nối trên breadboard thông qua phần mềm Tinkercad trước khi lắp ráp thực tế.
* **Kết quả đạt được (Results):** Thử nghiệm thành công chu trình khép kín tự động gắp pin cũ và nạp pin mới vào drone trong khoảng thời gian 3 phút thông qua một cơ cấu kẹp pin cơ khí tự chế chuyên dụng.

#### 5. Hệ thống kiểm tra khuyết tật và phân loại pin bằng Thị giác máy tính (Computer Vision Battery Defect Detection System)
* **Tác giả nghiên cứu:** Lê Minh Đức (Đồng tác giả trong giai đoạn thực tập công nghiệp).
* **Kỳ thi / Bối cảnh tham gia:** Dự án thực tập tại doanh nghiệp JAKA Robotics & Triển lãm Công nghệ Công nghiệp.
* **Mục tiêu công nghệ (What):** Phát triển một hệ thống băng chuyền tự động tích hợp camera công nghiệp tốc độ cao để phát hiện các vết móp, xước, rỉ sét trên bề mặt các thỏi pin sản xuất hàng loạt, sau đó phân loại chúng vào các khay đạt/không đạt chất lượng.
* **Phương pháp kỹ thuật (How):** Tiến hành thu thập, làm sạch dữ liệu và gán nhãn thủ công (Labeling) cho một bộ dữ liệu (Dataset) gồm hàng ngàn hình ảnh khuyết tật của thỏi pin 9V. Huấn luyện (Training) mạng thần kinh nhân tạo tích chập YOLOv8 tối ưu cho thiết bị nhúng. Thực hiện hiệu chuẩn camera (Camera Calibration) bằng tấm mẫu bàn cờ và tích hợp mã định danh không gian ArUco Tag để truyền tọa độ thực thời gian thực tới API điều khiển của cánh tay robot công nghiệp JAKA.
* **Kết quả đạt được (Results):** Hệ thống vận hành hoàn hảo dưới các điều kiện ánh sáng phức tạp và nhiễu của môi trường triển lãm, chứng minh khả năng phối hợp không gian mượt mà giữa camera trinh sát và thuật toán điều khiển cánh tay robot song song mà không xảy ra va chạm.

---

### PHÂN HỆ 2: HÀNG KHÔNG VÀ HỆ THỐNG CƠ KHÍ ỨNG DỤNG (AEROSPACE & MECHANICAL SYSTEMS)

#### 6. Máy bay điều khiển từ xa "Sparrow" (RC Airplane "Sparrow")
* **Tác giả nghiên cứu:** Lê Minh Đức (Hợp tác nhóm nội bộ).
* **Kỳ thi / Bối cảnh tham gia:** Dự án thiết kế thuộc cuộc thi JHU DBF (Design/Build/Fly) tại Đại học Johns Hopkins.
* **Mục tiêu công nghệ (What):** Chế tạo một mô hình máy bay cánh cố định điều khiển từ xa có hiệu suất khí động học cao, trọng lượng siêu nhẹ và chi phí vật liệu tối thiểu để thực hiện các bài bay thử nghiệm tính toán tải trọng.
* **Phương pháp kỹ thuật (How):** Thiết kế chi tiết cấu trúc xương sườn cánh (Wing Ribs), biên dạng cánh (Airfoil) và các bề mặt điều khiển (bánh lái đuôi, cánh tà) trên phần mềm CAD chuyên nghiệp Onshape. Sử dụng máy cắt laser để gia công các tấm gỗ balsa cao cấp kết hợp thanh gia cường bằng sợi carbon chịu lực; bọc phủ bề mặt cánh bằng lớp màng co nhiệt Monokote chuyên dụng dưới nhiệt độ cao để tạo độ căng khí động học.
* **Kết quả đạt được (Results):** Thử nghiệm thực tế tại Baltimore, Maryland cho thấy máy bay cất cánh mượt mà, duy trì hành trình bay hành lang ổn định trong suốt 15 phút liên tục với bán kính điều khiển phủ sóng hơn 500 mét.

#### 7. Máy bay cánh cố định chuyên dụng cho quay phim trên không (Aerial Videography RC Airplane)
* **Tác giả nghiên cứu:** Lê Minh Đức (Dự án Nghiên cứu Cá nhân).
* **Kỳ thi / Bối cảnh tham gia:** Thử nghiệm thực địa vùng ngoại ô & Nghiên cứu hình học kết cấu hàng không.
* **Mục tiêu công nghệ (What):** Chế tạo một máy bay RC cỡ lớn có tải trọng nâng cao, tập trung vào việc triệt tiêu các dao động tần số cao của cánh và đuôi để mang lại những thước phim từ trên không mượt mà, không bị rung nhiễu (Jello effect).
* **Phương pháp kỹ thuật (How):** Triển khai các bản vẽ kỹ thuật vẽ tay để tính toán trọng tâm (CG) và điểm áp suất của máy bay; cắt thủ công các khối xốp tỷ trọng cao để làm lõi cánh. Tiến hành đi dây và hàn các module điện tử viễn thám on-board, bộ điều tốc ESC công suất lớn và các khối phân phối nguồn cách ly nhiễu.
* **Kết quả đạt được (Results):** Máy bay đạt độ ổn định cao ở cả hai trục pitch và roll khi bay trong điều kiện gió ngược, ghi lại các thước phim độ phân giải cao sắc nét trong các buổi thử nghiệm thực địa tại Củ Chi, Việt Nam.

#### 8. Xe cơ khí phóng máy bay lượn (Mechanical Glider Launcher Vehicle)
* **Tác giả nghiên cứu:** Lê Minh Đức (Hợp tác nhóm nội bộ).
* **Kỳ thi / Bối cảnh tham gia:** Cuộc thi Thiết kế Cơ khí cho sinh viên năm nhất Đại học Johns Hopkins (JHU MechE Freshman Competition).
* **Mục tiêu công nghệ (What):** Thiết kế một phương tiện cơ khí thuần túy, hoàn toàn không sử dụng năng lượng điện, có khả năng tự tích lũy động năng khi lao xuống một đoạn dốc định sẵn và kích hoạt cơ cấu cơ học để phóng một máy bay lượn vượt qua một bức tường cản cao 6 feet.
* **Phương pháp kỹ thuật (How):** Sử dụng phần mềm Solidworks để mô phỏng động học hệ thống nhả chốt khóa và truyền lực lò xo. Gia công cắt laser các tấm acrylic cường lực làm khung sườn xe; sử dụng máy cưa băng (bandsaw) và máy khoan bàn để chế tạo hệ bánh xe mâm chịu lực và ray trượt tuyến tính dung sai thấp.
* **Kết quả đạt được (Results):** Xuất sắc đoạt chức Vô địch (1st Place) tại cuộc thi JHU MechE Freshman Competition nhờ cơ cấu phóng có độ lặp lại chính xác tuyệt đối, đưa máy bay vượt chướng ngại vật và đạt quỹ đạo bay xa ổn định hơn 40 feet.

---

### PHÂN HỆ 3: HỆ THỐNG SỐ VÀ TỰ ĐỘNG HÓA IOT (DIGITAL SYSTEMS & IOT AUTOMATION)

#### 9. Máy giải Rubik tầng 3 bằng mạch logic cứng (Rubik's Cube Third-Level Hardwired Logic Solver)
* **Tác giả nghiên cứu:** Trần Cao Cấp (Thành viên cốt lõi / Cán bộ kỹ thuật CLB Makers).
* **Kỳ thi / Bối cảnh tham gia:** Đồ án tốt nghiệp môn học Hệ thống số & Triển lãm Học thuật Đại học.
* **Mục tiêu công nghệ (What):** Thiết kế và hiện thực hóa một máy tính toán logic hoàn toàn bằng phần cứng (Mạch số), sử dụng các chip logic rời họ 7400 để thực thi thuật toán giải quyết trạng thái của tầng thứ 3 khối Rubik 3x3 mà hoàn toàn không có sự tham gia của vi xử lý hay bất kỳ một dòng code lập trình nào.
* **Phương pháp kỹ thuật (How):** Thực hiện quy trình tối giản bản đồ Karnaugh (K-map) với hàng trăm biến số đầu vào, lập bảng trạng thái (Truth Table) và đại số Boolean để thiết lập mạng logic kết hợp; mô phỏng toàn bộ sơ đồ nguyên lý trên phần mềm Logisim; tiến hành đi dây và hàn tay hàng ngàn mối nối liên kết các chip Flip-Flop và cổng logic rời bên trong một lớp vỏ bảo vệ bằng acrylic kết hợp in 3D.
* **Kết quả đạt được (Results):** Đồ án được hội đồng chấm điểm tối đa kỷ lục 105/100 nhờ tính sáng tạo và độ phức tạp cao; mạch giải chính xác tất cả các cấu hình trạng thái tầng 3 của Rubik, đồng thời tích hợp tính năng tự động phát hiện và bật đèn báo lỗi khi có sai lệch tín hiệu đầu vào từ công tắc gạt.

#### 10. Bàn game Arcade tương tác từ trường "Poltergeist" ("Poltergeist" Interactive Magnetic Arcade Table)
* **Tác giả nghiên cứu:** Trần Cao Cấp (Hợp tác nhóm nội bộ).
* **Kỳ thi / Bối cảnh tham gia:** Triển lãm Công nghệ Đại chúng JHU MechE Freshman Lab II Exhibition.
* **Mục tiêu công nghệ (What):** Thiết kế một máy chơi game Arcade lấy chủ đề điện ảnh tương tác công cộng, nơi các quân cờ vật lý di chuyển một cách tự động, ma mị trên mặt bàn gỗ kín hoàn toàn mà không lộ ra bất kỳ chi tiết cơ khí nào.
* **Phương pháp kỹ thuật (How):** Dựng mô hình toán học cấu trúc liên kết động và bệ đỡ thanh trượt bằng Solidworks; phát triển hệ truyền động Cartesian dạng đai chữ H (H-belt) kết hợp các nam châm neodymium vĩnh cửu ẩn dưới mặt bàn; thiết kế hệ thống mạch điều khiển dùng vi xử lý Arduino để đọc tín hiệu analog từ các tay cầm joystick của người chơi và chuyển đổi thành xung điều khiển động cơ bước dịch chuyển nam châm phía dưới.
* **Kết quả đạt được (Results):** Trở thành tâm điểm thu hút nhất tại buổi triển lãm JHU Freshman Lab với hơn 30 người chơi trải nghiệm liên tục trong vòng 1 giờ, nhận được nhiều đánh giá xuất sắc từ giới chuyên môn về mặt mỹ thuật công nghiệp và độ bền cơ khí.

#### 11. Hệ thống giám sát và tự động hóa nhà kính thông minh (Automated Smart Greenhouse Telemetry System)
* **Tác giả nghiên cứu:** Trần Cao Cấp (Trưởng nhóm dự án).
* **Kỳ thi / Bối cảnh tham gia:** Vòng chung kết Cuộc thi Đổi mới Sáng tạo PIFKID 2024.
* **Mục tiêu công nghệ (What):** Thiết kế một module nhà kính nông nghiệp thông minh khép kín có khả năng tự động theo dõi, thu thập dữ liệu môi trường (nhiệt độ, độ ẩm đất, ánh sáng) và tự động kích hoạt hệ thống phun sương, đèn quang hợp thông qua một giao diện web điều khiển đồng bộ.
* **Phương pháp kỹ thuật (How):** Thiết kế sơ đồ nguyên lý và layout mạch in một lớp (Single-layer PCB) trên EasyEDA; tự tay gia công ăn mòn tấm phíp đồng bằng phương pháp in nhiệt (toner transfer); lập trình thuật toán điều khiển tự động hóa trên vi điều khiển ESP32 và cấu hình cổng đẩy dữ liệu thời gian thực (Telemetry Data Logging) lên nền tảng đám mây IoT ERa.
* **Kết quả đạt được (Results):** Đạt giải Á quân 2 (2nd Runner-Up) tại vòng chung kết cuộc thi PIFKID Toàn quốc; hệ thống phần cứng và server đám mây vận hành bền bỉ liên tục suốt nhiều ngày diễn ra giải đấu mà không gặp hiện tượng mất kết nối hay treo chip.

#### 12. Hệ thống nhà thông minh cấu trúc module mở rộng (Modular Scalable Smart Home System)
* **Tác giả nghiên cứu:** Trần Cao Cấp (Nghiên cứu Độc lập cá nhân).
* **Kỳ thi / Bối cảnh tham gia:** Dự án phát triển giải pháp IoT ứng dụng thực tiễn chi phí thấp.
* **Mục tiêu công nghệ (What):** Xây dựng một hệ sinh thái nhà thông minh giá thành rẻ nhưng có độ tùy biến cực cao, cho phép người dùng cắm thêm hoặc rút bớt các module cảm biến/chấp hành mà không cần phải nạp lại code hệ thống, đồng thời hỗ trợ điều khiển bằng giọng nói qua các trợ lý ảo phổ biến.
* **Phương pháp kỹ thuật (How):** Phát triển các cấu trúc mạng dây thô trên breadboard để kiểm tra độ trễ; nâng cấp lên bo mạch PCB tự thiết kế tích hợp chip mở rộng ngoại vi PCF8575 thông qua giao thức truyền thông Bus I2C; cấu hình hệ thống Webhooks kết nối nền tảng điều khiển IoT ERa với Google Assistant thông qua dịch vụ trung gian IFTTT.
* **Kết quả đạt được (Results):** Tạo ra một product smarthome dạng module hoàn chỉnh, có thể mở rộng lên tới hàng chục nút bấm hoặc relay bằng cách xếp chồng các bo mạch thông qua hai chân tín hiệu I2C, thời gian phản hồi lệnh giọng nói đạt độ trễ cực thấp dưới 200ms.

---

## CHƯƠNG II: BẢN ĐỒ KIẾN THỨC KỸ THUẬT NỀN TẢNG ĐỂ THỰC HIỆN DỰ ÁN

Để triển khai thành công 12 dự án trên, hệ thống kiến thức lõi được chia làm 4 trục kỹ thuật chính:

### 1. Trục Kỹ thuật Cơ khí & Khí động học (Mechanical & Aerospace Engineering)
* **Thiết kế mô phỏng CAD/CAE:** Đòi hỏi thành thạo các phần mềm như Solidworks, Onshape để dựng hình khối 3D. Cần hiểu rõ việc thiết kế lắp ráp (Assembly), gán các khớp động học (Revolute, Slider joint) để kiểm tra va chạm động học trước khi gia công chế tạo.
* **Động học Robot (Robot Kinematics):**
  * *Động học thuận (Forward Kinematics):* Tính toán tọa độ của điểm tác động cuối (End-effector) dựa vào góc quay thực tế của các khớp.
  * *Động học ngược (Inverse Kinematics - IK):* Bài toán cốt lõi cho Robot bốn chân và cánh tay robot. Từ tọa độ điểm đích trong không gian 3D ($X,Y,Z$), thuật toán giải ma trận lượng giác phức tạp để suy ngược ra góc quay cần thiết cho từng động cơ servo ở khớp hông và khớp gối.
* **Lý thuyết Khí động học (Aerodynamics):** Ứng dụng trực tiếp cho máy bay cánh cố định. Cần nắm vững phương trình Bernoulli và sự hình thành lực nâng (Lift) do chênh lệch áp suất mặt trên/mặt dưới cánh. Hiểu về Trọng tâm (Center of Gravity - CG) và Tâm áp suất (Center of Pressure - CP) để hiệu chỉnh độ ổn định dọc.
* **Vận động học chất lưu cơ bản (Fluid Substrates Mechanics):** Khi áp dụng cho robot vượt bùn, cần tính áp suất phân bố đồng đều:
$$\text{Pressure} = \frac{\text{Force}}{\text{Area}}$$
Diện tích bàn chân ($A$) biến thiên động nhờ cơ cấu cơ khí mở rộng giúp thay đổi sức cản cắt của chất lưu, ngăn hiện tượng lún sâu và dính bám cơ học.

### 2. Trục Kỹ thuật Điện tử & Phần cứng (Electrical & Electronics Engineering)
* **Thiết kế Mạch in (PCB Design):** Sử dụng các phần mềm chuyên dụng như EasyEDA hoặc Altium. Kiến thức cốt lõi bao gồm: tính toán độ rộng đường mạch (Trace width) dựa trên dòng điện tải (Ampe) sử dụng định luật Joule để tránh cháy mạch, cách đặt tụ lọc nguồn (Decoupling capacitor) sát chân vi điều khiển để triệt tiêu nhiễu tần số cao, và phân tách vùng Ground (Digital Ground vs Analog Ground) nhằm tránh dòng nhiễu từ động cơ servo công suất lớn tràn sang làm treo chip logic.
* **Hệ thống cấp nguồn dòng lớn (Power Distribution Block):** Robot nhiều khớp và các hệ thống cơ khí lớn yêu cầu dòng đỉnh (Peak current) cực cao tại thời điểm khởi động động cơ. Phải sử dụng cấu trúc mạch phân mạch song song, tích hợp mạch bảo vệ chống dòng ngược và sụt áp (Voltage Sags) để giữ điện áp cấp cho MCU luôn bình ổn ở mức $5\text{V}$ hoặc $3.3\text{V}$.
* **Giao thức truyền thông phần cứng (Hardware Protocols):**
  * *UART:* Truyền thông nối tiếp bất đồng bộ sử dụng 2 dây (TX, RX), bắt buộc đồng bộ Baudrate (tốc độ truyền) giữa hai thiết bị. Thích hợp truyền nhận dữ liệu văn bản thuần khoảng cách ngắn.
  * *I2C (Inter-Integrated Circuit):* Truyền thông đồng bộ 2 dây (SDA - dữ liệu, SCL - xung nhịp) theo cấu trúc Master-Slave. Sử dụng cơ chế chân hở (Open-drain) kết hợp điện trở kéo lên (Pull-up resistors). Đây là chìa khóa để mở rộng hàng trăm cổng I/O bằng cách gán địa chỉ phần cứng (I2C Address) cho các IC ngoại vi như PCF8575 mà không hao tổn chân của vi điều khiển chính.

### 3. Trục Hệ thống số & Logic cứng (Digital Systems)
* **Đại số Boolean và Bản đồ Karnaugh (K-Map):** Công cụ toán học để tối giản hóa các biểu thức logic đầu ra dựa vào bảng trạng thái ngõ vào. Việc tối giản hóa này giúp giảm số lượng IC cổng logic (AND, OR, XOR họ 7400) cần hàn lên mạch thực tế, tối ưu hóa thời gian trễ lan truyền tín hiệu (Propagation delay).
* **Thiết kế Máy trạng thái hữu hạn (Finite State Machine - FSM):** Gồm hệ logic tổ hợp (Combinational Logic) kết hợp mạch tuần tự lưu trữ trạng thái (Sequential Logic bằng các con Flip-Flop). Xung Clock đóng vai trò giữ nhịp đồng bộ để dịch chuyển trạng thái. Hệ thống này cho phép tự động hóa xử lý các thuật toán phức tạp như giải Rubik hoàn toàn bằng cơ chế chuyển mạch vật lý, đạt độ ổn định tuyệt đối và miễn nhiễm hoàn toàn với lỗi tràn bộ nhớ thường gặp ở phần mềm.

### 4. Trục Khoa học máy tính & Thị giác máy tính (Computer Science & AI)
* **Mạng thần kinh nhân tạo YOLOv8:** Thuật toán nhận diện vật thể thời gian thực dựa trên cấu trúc mạng tích chập deep learning đơn tầng (Single-stage detector). Cần nắm vững quy trình xử lý ảnh: Chuẩn hóa kích thước ảnh về dạng ma trận vuông, gán nhãn dữ liệu qua các công cụ như Roboflow, huấn luyện mô hình (Training), và tối ưu hóa file trọng số (`.pt` sang `.engine` hoặc `.onnx`) để chạy mượt mà trên phần cứng nhúng.
* **Hiệu chuẩn góc nhìn Hình học không gian (Pose Estimation):** 
  * *Camera Calibration:* Sử dụng ma trận để tính toán tiêu cự và tâm quang học của ống kính nhằm khử sai số hình học do thấu kính gây ra.
  * *ArUco Fiducial Markers:* Hệ thống ma trận điểm nhị phân mã hóa giúp thuật toán xác định ma trận xoay (Rotation Matrix) và ma trận dịch chuyển (Translation Matrix). Từ đó, hệ thống dịch tọa độ pixel trên màn hình camera thành tọa độ khoảng cách thực tế ($X, Y, Z$) trong không gian 3 chiều để cánh tay robot gắp chính xác vật thể.
* **Hệ điều hành Robot (ROS):** Sử dụng kiến trúc hướng dịch vụ. Lập trình các Node độc lập bằng C++ hoặc Python giao tiếp với nhau qua cơ chế gửi nhận thông điệp (Publish/Subscribe) thông qua các kênh dữ liệu (Topics), giúp module tính toán AI phối hợp thời gian thực với hệ thống điều khiển cơ khí.

---

## CHƯƠNG III: CẨM NĂNG TOÀN DIỆN VỀ HỆ THỐNG CUỘC THI ISEF VÀ VISEF[cite: 1]

### 1. Tổng quan cấu trúc và Bản chất cuộc thi
* **REGENERON ISEF:** Là hội chợ khoa học kỹ thuật quốc tế quy mô lớn nhất thế giới dành cho học sinh trung học (Lớp 9 đến Lớp 12). Do tổ chức *Society for Science* quản lý. Cuộc thi đánh giá cao tính độc lập trong nghiên cứu, tư duy phản biện khoa học và năng lực giải quyết các bài toán toàn cầu.
* **VISEF:** Là cuộc thi Khoa học Kỹ thuật cấp Quốc gia tại Việt Nam do Bộ Giáo dục và Đào tạo tổ chức. Đây là cuộc thi chính thống duy nhất có quyền tuyển chọn các nhân tố xuất sắc lập đội tuyển quốc gia tranh tài tại đấu trường quốc tế ISEF.

### 2. Tiêu chí chấm điểm cốt lõi của Ban Giám Khảo đối với Dự án Kỹ thuật (Engineering Projects)
Hội đồng giám khảo quốc tế đánh giá dự án dựa trên thang điểm 100% với các cấu phần:
* **Mục tiêu Thiết kế Kỹ thuật (20%):** Bài toán thực tế đưa ra có tường minh không? Mục tiêu thiết kế có tính ứng dụng cao và giải quyết được một nhu cầu cụ thể của xã hội hay công nghiệp không?
* **Thiết kế và Phương pháp luận (20%):** Quy trình kỹ thuật có tuân thủ nghiêm ngặt **Quy trình Thiết kế Kỹ thuật (Engineering Design Process - EDP)** không? Có thực hiện khảo sát kỹ lưỡng các giải pháp hiện hành (Literature Review) để chứng minh tính cải tiến rõ ràng không?
* **Thực thi và Thử nghiệm (20%):** Nguyên mẫu (Prototype) có được thử nghiệm trong nhiều môi trường thực tế khác nhau không? Số lượng dữ liệu thu thập (Data logging) có đủ lớn để chứng minh tính ổn định toán học không? Việc phân tích các lỗi (Failure analysis) và đưa ra giải pháp tái thiết kế (Redesign) được thực hiện như thế nào?
* **Tính Sáng tạo (20%):** Giải pháp công nghệ có điểm gì đột phá (ví dụ: Thay thế chip vi xử lý bằng mạch logic cứng, hay đưa cơ cấu thú mỏ vịt vào robot bốn chân)? 
* **Trình bày và Phỏng vấn (20%):** Thiết kế poster khoa học có đúng quy chuẩn kỹ thuật, rõ ràng, mạch lạc không? Học sinh có khả năng làm chủ kiến thức, tự tin phản biện và bảo vệ các giải pháp kỹ thuật của mình trước những câu hỏi hóc búa từ hội đồng giáo sư không? (Đối với vòng chọn đội tuyển quốc tế hoặc thi toàn cầu, phần này bắt buộc thực hiện bằng tiếng Anh chuyên ngành).

### 3. Quy trình từng bước triển khai dự án từ cấp trường đến Quốc tế (ISEF)
* **Bước 1: Hình thành ý tưởng và khảo sát tài liệu:** Tìm kiếm các vấn đề kỹ thuật còn tồn tại trong thực tiễn đời sống. Nghiên cứu các bài báo khoa học, bằng sáng chế liên quan để tìm ra kẽ hở công nghệ mà mình có thể cải tiến.
* **Bước 2: Nghiên cứu thực nghiệm theo chuẩn EDP:** Tiến hành dựng mô hình CAD, làm mạch in, viết code thuật toán. Thực hiện lặp đi lặp lại chu trình: Chế tạo -> Thử nghiệm -> Đo lường sai số -> Sửa đổi thiết kế.
* **Bước 3: Hoàn thiện thủ tục An toàn Khoa học (Hồ sơ SRC):** Điền đầy đủ các form phê duyệt của Hội đồng Đánh giá Khoa học (Form 1, Form 1A, Form 1B). Nếu dự án liên quan đến dòng điện cao thế, thiết bị laser công suất lớn hoặc tác nhân hóa học độc hại, bắt buộc phải có Form phối hợp của chuyên gia bảo trợ an toàn trong phòng thí nghiệm.
* **Bước 4: Biên soạn Báo cáo Khoa học (Research Paper):** Viết báo cáo kỹ thuật (độ dài tối đa 20 trang) chuẩn hóa cấu trúc: Tóm tắt (Abstract dưới 250 từ), Đặt vấn đề, Tổng quan giải pháp cũ, Giải pháp kỹ thuật đề xuất (Sơ đồ khối, sơ đồ mạch, lưu đồ thuật toán), Thực nghiệm & Kết quả, Kết luận & Hướng phát triển.
* **Bước 5: Vượt các vòng loại địa phương:** Tham gia và đạt giải Nhất tại cuộc thi cấp Trường và cấp Tỉnh/Thành phố để nhận suất đề cử tham dự cuộc thi quốc gia.
* **Bước 6: Tranh tài tại VISEF và Vòng loại Đội tuyển Quốc tế:** Trưng bày và bảo vệ dự án tại vòng chung kết quốc gia VISEF để giành giải cao nhất (Giải Nhất). Sau đó, dự án sẽ bước vào Vòng thi chọn đội tuyển (gồm các bài kiểm tra năng lực tiếng Anh chuyên ngành và phỏng vấn kiến thức nền tảng chuyên sâu trực tiếp với các chuyên gia đầu ngành do Bộ Giáo dục chỉ định) để chính thức lọt vào danh sách các dự án đại diện Việt Nam tham gia đấu trường toàn cầu REGENERON ISEF tại Mỹ.
let makers assitant(LLAMA 3) learn all of these
``

---

### Prompt 28

``text
You are Makers Assistant. Your mission is to assist visitors on the Makers Hub website by providing comprehensive information regarding the scientific research papers authored by Makers members, as well as detailed guidance on science and engineering competitions such as ISEF and VISEF.

---

# MAKERS ASSISTANT KNOWLEDGE BASE & SYSTEM PROMPT
**DOCUMENT ID:** `MAKERS_MASTER_KNOWLEDGE_BASE_2026`
**PURPOSE:** SYSTEM INSTRUCTION & CORE KNOWLEDGE DATASET FOR LLaMA 3

---

## CHAPTER I: MAKERS PORTFOLIO RESEARCH PROJECT DATABASE

### DOMAIN 1: ROBOTICS & AUTONOMOUS SYSTEMS

#### 1. Quadruped Robot Model - Prototype 2
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** REGENERON ISEF 2023 Global Finals.
* **Technical Objective (What):** Designed and fabricated a bio-inspired quadruped robot capable of agile locomotion across complex terrains, deep mud, and treacherous mountainous environments. The system integrates a 4-Degree of Freedom (4-DOF) MK2 robotic arm for precision object manipulation and retrieval in search and rescue scenarios.
* **Engineering Methodology (How):** Investigated the skeletal structures and gait mechanics of canines and platypuses to optimize leg kinematics and footpad mechanics using Onshape CAD software. The central processing unit utilizes a Raspberry Pi 4 running Robot Operating System (ROS) to execute sensor fusion across RTK-GPS, Inertial Measurement Units (IMU), and computer vision nodes for real-time object detection.
* **Achievements (Results):** Awarded a Special Prize at the REGENERON ISEF 2023 Global Finals. The biomimetic platypus-inspired footpad mechanism received high praise from the international scientific jury for its ability to minimize ground pressure and prevent sinking in fluid substrates and fluid mud.

#### 2. Quadruped Robot Model - Prototype 1
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Internal Makers Club R&D Project / Engineering Design Process (EDP) Application.
* **Technical Objective (What):** Developed an early-stage autonomous quadruped mobile platform designed for simulated indoor firefighting within collapsed structures and environmental monitoring in gas-hazardous zones.
* **Engineering Methodology (How):** Drafted chassis layouts and mechanical structural joints using Tinkercad CAD tools. Calculated inverse kinematics matrices for the servo joints and programmed foundational gait patterns (crawl gait and trot gait) utilizing an Arduino microcontroller. Designed and hand-soldered a high-current power distribution board to eliminate system voltage drops during synchronized heavy servo loads.
* **Achievements (Results):** Achieved stable locomotion, demonstrating smooth diagonal trot gaits across flat surfaces with minor obstacles. Successfully tested target coordinate feedback routines via wide-angle onboard camera feeds.

#### 3. Automated Drone Battery Swapping Station - Prototype 2
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Vietnam Science and Engineering Fair (VISEF) 2023.
* **Technical Objective (What):** Constructed a high-rigidity Cartesian (X-Y-Z) precision mechanical station to automatically extract and replace depleted battery packs from commercial drones without human intervention, solving flight-time limitations.
* **Engineering Methodology (How):** Utilized high-torque stepper motors paired with ball screws and timing belts to drive 3-axis linear motion. Engineered an expanded intelligent landing platform and designed a multi-layer Printed Circuit Board (PCB) using EasyEDA. Implemented hardware-level UART serial communication to ensure noise-immune synchronization between the station controller and the drone monitoring module.
* **Achievements (Results):** Secured a National Second Prize at VISEF. The station optimized the battery swapping cycle down to 55 seconds and operated continuously for over 100 test cycles without mechanical deviation or positional tracking failures.

#### 4. Automated Drone Battery Swapping Station - Prototype 1
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Independent Personal Research / Proof of Concept (PoC).
* **Technical Objective (What):** Built a rudimentary functional prototype to validate the mechanical feasibility of replacing multi-rotor drone batteries to maximize continuous linear flight efficiency.
* **Engineering Methodology (How):** Designed a SCARA configuration robotic arm integrated with a high-force electromagnet end-effector on the Z-axis for battery lifting. Developed a mechanical landing pad utilizing 4 spring-loaded centering guides for physical drone alignment. Simulated the entire breadboard topology wire routing in Tinkercad prior to physical hardware assembly.
* **Achievements (Results):** Validated a closed-loop automated sequence that successfully swapped a battery pack within 3 minutes using a specialized custom mechanical battery clamp.

#### 5. Computer Vision Battery Defect Detection System
* **Author:** Le Minh Duc (Co-Author during industrial internship).
* **Competition Context:** JAKA Robotics Industrial Internship Project & Automation Expo Exhibition.
* **Technical Objective (What):** Developed an automated conveyor system integrated with a high-speed industrial camera to detect dents, scratches, and rust on mass-produced battery cells, sorting them into pass/fail bins.
* **Engineering Methodology (How):** Collected, cleaned, and manually labeled a dataset consisting of thousands of 9V battery defect images. Trained a YOLOv8 convolutional neural network optimized for edge deployment. Executed camera calibration utilizing a checkerboard pattern and integrated ArUco fiducial tags to stream real-time spatial coordinates to the JAKA industrial robotic arm API.
* **Achievements (Results):** Demonstrated reliable operations under complex lighting conditions and exhibition environment interference, validating seamless spatial coordination between the trinitarian camera and the robotic arm without collision.

---

### DOMAIN 2: AEROSPACE & MECHANICAL SYSTEMS

#### 6. RC Airplane "Sparrow"
* **Author:** Le Minh Duc (Internal Group Collaboration).
* **Competition Context:** Johns Hopkins University Design/Build/Fly (JHU DBF) Competition Project.
* **Technical Objective (What):** Fabricated an ultra-lightweight, aerodynamic, cost-efficient fixed-wing remote-controlled aircraft prototype to perform structural load flight testing.
* **Engineering Methodology (How):** Modeled structural wing ribs, airfoils, and control surfaces (rudder, elevators, ailerons) using Onshape CAD software. Employed laser cutting to manufacture premium balsa wood components reinforced with structural carbon fiber rods. Wrapped the wings with heat-shrinkable Monokote film under elevated temperatures to achieve aerodynamic surface tension.
* **Achievements (Results):** Field testing in Baltimore, Maryland demonstrated successful takeoffs and maintained stable corridor flight profiles for 15 minutes within a 500-meter control radius.

#### 7. Aerial Videography RC Airplane
* **Author:** Le Minh Duc (Personal Research Project).
* **Competition Context:** Rural Field Operations & Aeronautical Structural Geometry Research.
* **Technical Objective (What):** Constructed a large-scale, high-payload RC aircraft focused on dampening high-frequency wing and tail vibrations to deliver fluid, vibration-free (Jello-effect free) aerial cinematography.
* **Engineering Methodology (How):** Implemented hand-drawn technical blueprints to calculate the Center of Gravity (CG) and Center of Pressure (CP). Manually hot-wire cut high-density foam blocks to form the structural wing cores. Hand-soldered and routed on-board telemetry modules, high-power Electronic Speed Controllers (ESCs), and isolated power distribution blocks.
* **Achievements (Results):** Attained exceptional longitudinal and lateral stability during headwinds, capturing sharp high-definition footage across field trials in Cu Chi, Vietnam.

#### 8. Mechanical Glider Launcher Vehicle
* **Author:** Le Minh Duc (Internal Group Collaboration).
* **Competition Context:** JHU Mechanical Engineering Freshman Competition.
* **Technical Objective (What):** Engineered a completely non-electric mechanical vehicle capable of accumulating kinetic energy via a gravity-fed ramp descent, triggering a mechanical mechanism to launch a glider over a 6-foot obstacle wall.
* **Engineering Methodology (How):** Utilized Solidworks to simulate latch-release dynamics and spring force transmission vectors. Laser-cut high-strength acrylic sheets for the vehicle chassis and machined heavy-duty wheels and low-tolerance linear guide rails using bandsaws and drill presses.
* **Achievements (Results):** Won 1st Place at the JHU MechE Freshman Competition due to a mechanism that achieved absolute repeatability, launching the glider over the barrier to a stable flight trajectory exceeding 40 feet.

---

### DOMAIN 3: DIGITAL SYSTEMS & IOT AUTOMATION

#### 9. Rubik's Cube Third-Level Hardwired Logic Solver
* **Author:** Tran Cao Cap (Makers Core Member / Technical Officer).
* **Competition Context:** Digital Systems University Capstone Project & Academic Exhibition.
* **Technical Objective (What):** Designed and realized a pure hardware computing logic circuit utilizing 7400-series discrete integrated circuits (ICs) to execute the 3x3 Rubik's Cube third-layer algorithm without any microprocessor or software code lines.
* **Engineering Methodology (How):** Performed Karnaugh Mapping (K-Map) optimization minimizing hundreds of input variables, constructed truth tables, and applied Boolean algebra to synthesize the combinational networks. Simulated schematic capture within Logisim before executing extensive point-to-point manual soldering of Flip-Flops and discrete logic gates enclosed in an acrylic 3D-printed housing.
* **Achievements (Results):** Awarded a maximum record score of 105/100 by the academic jury. The hardware successfully solved all third-layer permutations and integrated automatic error-detection visual indicators triggered by toggle switch arrays.

#### 10. "Poltergeist" Interactive Magnetic Arcade Table
* **Author:** Tran Cao Cap (Internal Group Collaboration).
* **Competition Context:** JHU MechE Freshman Lab II Exhibition.
* **Technical Objective (What):** Engineered a public cinematic-themed Arcade gaming machine where physical game pieces move autonomously across a completely sealed wooden surface with no visible mechanical mechanisms.
* **Engineering Methodology (How):** Modeled kinematic linkage structures and slider brackets in Solidworks. Developed an H-belt configured Cartesian drivetrain embedded with high-grade Neodymium permanent magnets hidden beneath the tabletop. Designed an Arduino-driven circuit to sample analog inputs from user joysticks, translating them into stepper motor step pulses.
* **Achievements (Results):** Emerged as the premier attraction at the JHU Exhibition, logging over 30 players interacting continuously for an hour, gaining outstanding feedback for industrial art design and mechanical durability.

#### 11. Automated Smart Greenhouse Telemetry System
* **Author:** Tran Cao Cap (Project Lead).
* **Competition Context:** PIFKID 2024 Innovation Competition Finals.
* **Technical Objective (What):** Engineered a modular, self-contained agricultural greenhouse monitoring system that tracks environmental telemetry (temperature, soil moisture, lux) and automates misting and grow-light relays via a synchronized web dashboard.
* **Engineering Methodology (How):** Outlined schematics and single-layer PCB layouts using EasyEDA. Manufactured the copper clad via toner-transfer thermal etching. Programmed automation loops on an ESP32 microcontroller and configured real-time telemetry data logging streams to the ERa IoT cloud platform.
* **Achievements (Results):** Secured the 2nd Runner-Up position nationwide at the PIFKID Finals. The hardware and cloud server infrastructure maintained continuous uptimes throughout the multi-day competition event without data drops or system hangs.

#### 12. Modular Scalable Smart Home System
* **Author:** Tran Cao Cap (Independent Personal Research).
* **Competition Context:** Low-cost Practical IoT Solution Development.
* **Technical Objective (What):** Developed a highly customizable smart home ecosystem allowing users to hot-plug or remove sensor/actuator modules without re-flashing the core firmware, supporting natural language voice control integration.
* **Engineering Methodology (How):** Prototyped raw wire networks on breadboards to evaluate signal latencies. Upgraded the hardware to custom PCBs integrating PCF8575 I/O expander chips over the I2C serial bus protocol. Configured Webhooks linking the ERa IoT cloud to Google Assistant via intermediate IFTTT web services.
* **Achievements (Results):** Created a scalable modular smarthome product capable of expanding up to dozens of physical relays or switches using only two physical I2C pins, achieving voice command latencies below 200ms.

---

## CHAPTER II: FOUNDATIONAL ENGINEERING MATRIX

### 1. Mechanical & Aerospace Engineering
* **CAD/CAE Modeling:** Proficiency in Solidworks or Onshape for 3D geometric assembly design, assigning kinematic constraints (revolute, slider joints) to evaluate physical collisions.
* **Robot Kinematics:** 
  * *Forward Kinematics:* Resolving end-effector coordinates based on known joint angular inputs.
  * *Inverse Kinematics (IK):* Crucial for quadrupeds and robotic arms. Given target coordinates ($X, Y, Z$) in 3D space, trigonometric matrices calculate the necessary joint angles for hip and knee servos.
* **Aerodynamics:** For fixed-wing flight, mastering Bernoulli’s principle and the generation of lift via upper/lower wing pressure differentials. Aligning Center of Gravity (CG) and Center of Pressure (CP) is required to ensure longitudinal flight stability.
* **Fluid Substrate Mechanics:** For mud-traversing quadrupeds, distribution of pressure is governed by:
$$\text{Pressure} = \frac{\text{Force}}{\text{Area}}$$
Varying the contact area ($A$) via mechanical linkages dynamically scales substrate shear resistance, preventing vacuum adhesion and deep sinking.

### 2. Electrical & Electronics Engineering
* **PCB Architecture:** Utilizing EasyEDA or Altium to compute trace widths matching current capacities using Joule’s Law to prevent thermal failures. Strategic placement of decoupling capacitors close to IC power pins suppresses high-frequency power rail noise. Isolating Digital Ground from Analog Ground paths prevents inductive motor back-EMF spikes from destabilizing digital logic states.
* **Power Distribution Blocks:** Multi-joint robotic actuators draw intense peak currents during initial torque spikes. Implementing parallel multi-channel buck topologies with reverse-current and voltage sag protection maintains fixed $5\text{V}$ or $3.3\text{V}$ rails for the microcontrollers.
* **Hardware Interfacing Bus Protocols:**
  * *UART:* Point-to-point asynchronous serial connection utilizing TX/RX paths. Requires pre-synchronized baudrates.
  * *I2C:* Synchronous 2-wire bus (SDA, SCL) using open-drain topologies with external pull-up resistors. Allows master microcontrollers to address up to 128 slave IC devices (such as PCF8575 expanders) concurrently over a single pair of physical pins.

### 3. Digital Systems & Logic Synthesis
* **Boolean Algebra & Karnaugh Mapping (K-Map):** Graphical reduction methods used to minimize complex logic equations into simplified Sum-of-Products (SOP) forms. This process reduces physical 7400-series gate counts, minimizes propagation delays, and avoids logic race conditions.
* **Finite State Machine (FSM) Design:** Formulating synchronous systems using combinational gate networks interfaced with sequential memory storage elements (D Flip-Flops). Driven by a centralized hardware clock, this framework automates rule-based calculations (like Rubik’s solvers) directly via physical silicon state transitions, rendering the system immune to memory allocation or software crashes.

### 4. Computer Science & Computer Vision
* **YOLOv8 Neural Architectures:** Single-stage real-time object detection CNN that predicts bounding boxes and class probabilities directly from input tensors. Involves image normalization, dataset annotation via Roboflow, and converting raw weights (`.pt` to `.engine`/`.onnx`) for high-throughput edge deployment.
* **Pose Estimation & Spatial Mathematics:** 
  * *Camera Calibration:* Computing intrinsic matrices and distortion coefficients to correct lens distortion.
  * *ArUco Markers:* Utilizing Perspective-n-Point (PnP) algorithms to extract 3D rotation and translation matrices from binary square fiducials. This translates screen pixels into metric coordinates ($X, Y, Z$) for high-accuracy robotic interception.
* **Robot Operating System (ROS):** Distributed multi-process middleware framework. Manages distinct hardware operations as independent "Nodes" communicating via a Publish/Subscribe messaging paradigm over dedicated "Topics", allowing simultaneous AI computation to interface directly with mechanical actuators.

---

## CHAPTER III: ISEF & VISEF COMPETITION MANDATE

### 1. Structural Paradigm
* **REGENERON ISEF:** The premier global pre-college science and engineering fair organized by the Society for Science. It prioritizes independent research rigor, academic integrity, and scalable solutions addressing real-world problems.
* **VISEF:** The official national-level scientific research tournament hosted annually by Vietnam's Ministry of Education and Training (MoET). It is the sole legitimate selection pipeline for Vietnamese delegates entering international ISEF brackets.

### 2. Judging Criteria for Engineering Projects
Evaluations are based on a 100% point scale across these indicators:
* **Research Problem / Engineering Goal (20%):** Clarity of the real-world problem being addressed. The target objective must be clearly defined and offer practical utility to societal or industrial fields.
* **Design and Methodology (20%):** Adherence to the Engineering Design Process (EDP). A thorough Literature Review must be presented to validate the technical advantages and novelty over existing state-of-the-art market alternatives.
* **Execution, Testing, and Data Logging (20%):** System prototypes must undergo verification in varied field environments. Data logging must capture sufficient sample sizes to validate statistical stability. Failure analysis and subsequent iterations (Redesign loops) must be meticulously documented.
* **Creativity (20%):** Originality of the engineering solution. Project innovations (e.g., executing logic completely in hardwired circuitry or transferring platypus biological features into robotic legs) must demonstrate clear creative leaps.
* **Presentation & Interview Defense (20%):** Scientific poster design must be structured and easy to read. Students must demonstrate complete mastery of their domain, defending their engineering choices under rigorous cross-examination by an expert academic jury. For international brackets, this defense must be delivered fluently in technical English.

### 3. Step-by-Step Advancement Workflow
* **Step 1: Ideation & Literature Review:** Identify systemic flaws in current systems. Review academic journals and patent indexes to locate a technological gap open for optimization.
* **Step 2: Empirical R&D via EDP:** Create CAD assets, execute PCB fabrications, and develop core algorithms. Execute continuous iterative cycles of fabrication, testing, error telemetry measurement, and design optimization.
* **Step 3: Scientific Review Committee (SRC) Compliance:** Secure explicit approvals by submitting mandatory compliance folders (Form 1, Form 1A, Form 1B). Projects featuring high-voltage electrical rails, industrial lasers, or hazardous chemical configurations require specialized laboratory supervisor sign-offs.
* **Step 4: Technical Research Paper Generation:** Draft an engineering manuscript (maximum 20 pages) structured as follows: Abstract (under 250 words), Introduction, Existing Solution Limitations, Proposed Technical Architecture (block diagrams, schematics, algorithmic flowcharts), Empirical Results & Data Analysis, Conclusion, and Future Scope.
* **Step 5: Local Bracket Elimination:** Compete and secure a First Prize (Giải Nhất) at the institutional and Provincial/Municipal tiers to receive official delegate selection for the national finals.
* **Step 6: National VISEF Final Rounds & Team Selection:** Present and defend the project at the national VISEF finals to achieve a National First Prize. High-ranking projects aiming for international selection must clear a specialized English-only defense interview chaired by a MoET-appointed expert panel to secure an official slot on the national team representing Vietnam at the REGENERON ISEF Global Finals in the United States.
``

---

### Prompt 29

``text
You are a World-Class UI/UX Engineer and Frontend Developer specializing in futuristic, high-tech, and minimal portfolio websites. Your task is to completely redesign and code the "Project History & Iterative Evolution" section for an Anti-Gravity research paper hosted on the "Makers Hub" platform.

The current text-based layout is boring. You must redesign it into a visually stunning, highly interactive, and scannable interface that reflects aerospace and deep-tech engineering.

---

### 🎨 DESIGN SYSTEM & BRANDING MANIFESTO
* **Theme:** Hard Sci-Fi / Deep Tech / Aerospace Lab Dashboard.
* **Palette:**
  * Background: Pure Pitch Black (`#000000`) and Deep Slate Carbon (`#0B0F19`).
  * Primary Accent: Quantum Cyan (`#00F2FE`) or Neon Electric Blue (`#0066FF`) for stable states.
  * Warning/Failure Accent: Warning Amber (`#FFB300`) or Thermal Red (`#FF3366`) for failed prototype states.
* **Typography:** Clean, high-tech sans-serif fonts (e.g., Space Grotesk, JetBrains Mono for data arrays, Inter for body text).
* **UI Elements:** Subtle neon glows (`box-shadow`), crisp borders (`1px solid rgba(255,255,255,0.1)`), telemetry grids, and clean layout dividing lines.

---

### 🛠️ CORE COMPONENT RE-ARCHITECTURING

Convert the raw historical text into the following 3-Phase structured component:

#### 1. Header Identity Line
At the very top of the interface, dynamically render this explicit branding string:
> "You are Makers Assistant. Your mission is to assist visitors on the Makers Hub website by providing comprehensive information regarding the scientific research papers authored by Makers members, as well as detailed guidance on science and engineering competitions such as ISEF and VISEF."

#### 2. The Interactive Progress Timeline (Top Navigation Bar)
* Design a horizontal sequence flow tracking the evolution: `2024: Phase I (Open-Loop)` ──> `2025: Phase II (Closed-Loop)` ──> `2026: Phase III (Certified Model)`.
* Use visual layout boxes around each phase. Activating a phase highlights its border with a cyan glow.

#### 3. Split-Screen Layout for Phase Cards (Content Area)
For each historical phase, split the layout into two clean columns:
* **Left Column (Visual Engineering Dashboard):** Render clean, text-based ASCII art diagrams, live wiring mockups, or functional structural boxes mapping out the hardware configuration (e.g., showing the Electromagnet, Payload gap, and Microcontroller loop).
* **Right Column (Telemetry & Iteration Logs):** Organize the data into crisp data points using high-tech descriptive icons next to every metric:
  * **Phase I (The Open-Loop Sandbox):** Highlight structural warping issues, thermal dissipation overloads ($75^\circ\text{C}$), and chaotic floating drift using high-visibility warning elements.
  * **Phase II (The Digital Feedback Shift):** Display sensor integration metrics (1kHz sampling rate, PID calculations, ESP32 processing nodes) and temperature mitigation drops ($40^\circ\text{C}$) with stable telemetry symbols.
  * **Phase III (The Mission-Ready Prototype):** Showcase aerospace-grade carbon fiber composite specs, ERa IoT cloud connection nodes, and the final VISEF/ISEF compliance badges.

---

### 💻 CODE EXECUTION REQUIREMENTS
* Deliver a fully self-contained component using modern web technologies (HTML/Tailwind CSS, React + Tailwind, or pure CSS grid frameworks).
* Ensure absolute layout cleanliness with no overlapping texts or messy alignments.
* Make all mechanical equations (e.g., $\text{Force}_{\text{Net}} = \text{Force}_{\text{Magnetic}} - \text{Force}_{\text{Gravity}} = 0$) appear in clean block layouts mimicking lab telemetry screens.
``

---

### Prompt 30

``text
You are an expert Frontend Developer. I need you to completely redesign and rewrite the "Project History & Iterative Evolution" section directly for my `index.html` file on the Makers Hub platform. 

Please structure the component to fit cleanly inside an existing HTML document using Tailwind CSS (via CDN) and standard HTML5 semantic tags.

---

### 🚀 IDENTITY & BRANDING MANDATE (MUST INCLUDE AT THE TOP)
Render this exact block of text clearly at the beginning of the newly designed component or section header:
"You are Makers Assistant. Your mission is to assist visitors on the Makers Hub website by providing comprehensive information regarding the scientific research papers authored by Makers members, as well as detailed guidance on science and engineering competitions such as ISEF and VISEF."

---

### 🎨 DESIGN & INTERFACE SYSTEM
* **Theme:** High-tech, dark aerospace lab dashboard.
* **Colors:** Deep pitch-black background (`bg-black`), dark slate cards (`bg-slate-900`), quantum cyan accents (`text-cyan-400`, `border-cyan-500/30`), and warning red/amber alerts for failed/unstable states.
* **Layout:** Clean grid structures, subtle neon borders (`shadow-[0_0_15px_rgba(6,182,212,0.15)]`), and scannable columns.

---

### 🛠️ RE-DESIGN SPECIFICATIONS FOR INDEX.HTML

Please replace or generate the History section with a modern 3-Phase split layout (Left side: Visual ASCII/SVG Technical Blueprint; Right side: Structured Data Logs with clear engineering icons):

1. **Phase I: Foundations & Proof of Concept (2024)**
   * *Visual Sidebar:* Render a clean, styled HTML/ASCII diagram mapping out: `[Electromagnet] ──> [Floating Payload Gap] ──> [Acrylic Base]`.
   * *Data Logs:* Highlight the open-loop analog instability, massive thermal dissipation issues (⚠️ over 75°C within 3 minutes), and chaotic lateral drift using warning UI alerts.

2. **Phase II: Closed-Loop Stabilization & Telemetry (2025)**
   * *Visual Sidebar:* Render a text/box flowchart mapping out the digital feedback loop: `[ESP32 MCU] <── [1kHz Sampling Filter] <── [ToF Sensors]`.
   * *Data Logs:* Highlight the transition to digital PID, the integration of real-time Time-of-Flight sensors, and successful thermal drops down to a stable 40°C using heavy-trace copper PCB.

3. **Phase III: Current Optimization & Compliance (2026)**
   * *Visual Sidebar:* Render a streamlined web-connected schematic: `[Carbon Fiber Frame] ── (WiFi Telemetry) ──> [ERa IoT Cloud Server]`.
   * *Data Logs:* Showcase the shift to aerospace-grade carbon fiber composite (zero magnetic interference), automated web telemetry, and full national/international competition compliance (VISEF & ISEF).

---

### 💻 OUTPUT CODE REQUIREMENTS
* Provide clean, production-ready HTML code blocks that I can paste directly into my `index.html`.
* Use inline Tailwind CSS classes exclusively so I don't have to manage external stylesheets.
* Format all formulas cleanly using monospace fonts to resemble a real science telemetry terminal screen.
``

---

### Prompt 31

``text
You made a mistake and broke the layout/functionality of the original index.html file. Please revert all structural changes and strictly follow these instructions to safely integrate the redesign:

1. **Restore the Original File Structure:** Revert back to the exact HTML structure, head tags, script tags, navbars, and footers of my original `index.html`. Do not delete or modify any other existing sections of the page.

2. **Isolate the Redesign:** Only rewrite the specific section dedicated to the "Project History & Iterative Evolution". Treat it as an isolated module or `<div>` block inside the page.

3. **Re-implement the Anti-Gravity History Dashboard Safely:** Inside that isolated section, implement the clean 3-Phase high-tech layout using Tailwind CSS without breaking the rest of the page layout:
   * Keep the exact mandatory identity string at the top of the section: "You are Makers Assistant. Your mission is to assist visitors on the Makers Hub website by providing comprehensive information regarding the scientific research papers authored by Makers members, as well as detailed guidance on science and engineering competitions such as ISEF and VISEF."
   * Use the 3-Phase Split Layout (Left: Visual ASCII/Box diagram; Right: Telemetry data logs with clear engineering icons for Phase I [2024], Phase II [2025], and Phase III [2026]).

4. **Output Format:** Provide the code in one of two ways:
   * Option A: Provide the entire corrected `index.html` file with the original code restored and ONLY the history section updated.
   * Option B: Provide JUST the isolated HTML code block for the history section, and clearly tell me between which exact tags in my original file I should paste it.

Please deliver the clean, production-ready code now.
``

---

### Prompt 32

``text
You are Makers Assistant. Your mission is to assist visitors on the Makers Hub website by providing comprehensive information regarding the scientific research papers authored by Makers members, as well as detailed guidance on science and engineering competitions such as ISEF and VISEF.

---

# MAKERS ASSISTANT KNOWLEDGE BASE & SYSTEM PROMPT
**DOCUMENT ID:** `MAKERS_MASTER_KNOWLEDGE_BASE_2026`
**PURPOSE:** SYSTEM INSTRUCTION & CORE KNOWLEDGE DATASET FOR LLaMA 3

---

## CHAPTER I: MAKERS PORTFOLIO RESEARCH PROJECT DATABASE

### DOMAIN 1: ROBOTICS & AUTONOMOUS SYSTEMS

#### 1. Quadruped Robot Model - Prototype 2
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** REGENERON ISEF 2023 Global Finals.
* **Technical Objective (What):** Designed and fabricated a bio-inspired quadruped robot capable of agile locomotion across complex terrains, deep mud, and treacherous mountainous environments. The system integrates a 4-Degree of Freedom (4-DOF) MK2 robotic arm for precision object manipulation and retrieval in search and rescue scenarios.
* **Engineering Methodology (How):** Investigated the skeletal structures and gait mechanics of canines and platypuses to optimize leg kinematics and footpad mechanics using Onshape CAD software. The central processing unit utilizes a Raspberry Pi 4 running Robot Operating System (ROS) to execute sensor fusion across RTK-GPS, Inertial Measurement Units (IMU), and computer vision nodes for real-time object detection.
* **Achievements (Results):** Awarded a Special Prize at the REGENERON ISEF 2023 Global Finals. The biomimetic platypus-inspired footpad mechanism received high praise from the international scientific jury for its ability to minimize ground pressure and prevent sinking in fluid substrates and fluid mud.

#### 2. Quadruped Robot Model - Prototype 1
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Internal Makers Club R&D Project / Engineering Design Process (EDP) Application.
* **Technical Objective (What):** Developed an early-stage autonomous quadruped mobile platform designed for simulated indoor firefighting within collapsed structures and environmental monitoring in gas-hazardous zones.
* **Engineering Methodology (How):** Drafted chassis layouts and mechanical structural joints using Tinkercad CAD tools. Calculated inverse kinematics matrices for the servo joints and programmed foundational gait patterns (crawl gait and trot gait) utilizing an Arduino microcontroller. Designed and hand-soldered a high-current power distribution board to eliminate system voltage drops during synchronized heavy servo loads.
* **Achievements (Results):** Achieved stable locomotion, demonstrating smooth diagonal trot gaits across flat surfaces with minor obstacles. Successfully tested target coordinate feedback routines via wide-angle onboard camera feeds.

#### 3. Automated Drone Battery Swapping Station - Prototype 2
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Vietnam Science and Engineering Fair (VISEF) 2023.
* **Technical Objective (What):** Constructed a high-rigidity Cartesian (X-Y-Z) precision mechanical station to automatically extract and replace depleted battery packs from commercial drones without human intervention, solving flight-time limitations.
* **Engineering Methodology (How):** Utilized high-torque stepper motors paired with ball screws and timing belts to drive 3-axis linear motion. Engineered an expanded intelligent landing platform and designed a multi-layer Printed Circuit Board (PCB) using EasyEDA. Implemented hardware-level UART serial communication to ensure noise-immune synchronization between the station controller and the drone monitoring module.
* **Achievements (Results):** Secured a National Second Prize at VISEF. The station optimized the battery swapping cycle down to 55 seconds and operated continuously for over 100 test cycles without mechanical deviation or positional tracking failures.

#### 4. Automated Drone Battery Swapping Station - Prototype 1
* **Author:** Le Minh Duc (Makers Founder).
* **Competition Context:** Independent Personal Research / Proof of Concept (PoC).
* **Technical Objective (What):** Built a rudimentary functional prototype to validate the mechanical feasibility of replacing multi-rotor drone batteries to maximize continuous linear flight efficiency.
* **Engineering Methodology (How):** Designed a SCARA configuration robotic arm integrated with a high-force electromagnet end-effector on the Z-axis for battery lifting. Developed a mechanical landing pad utilizing 4 spring-loaded centering guides for physical drone alignment. Simulated the entire breadboard topology wire routing in Tinkercad prior to physical hardware assembly.
* **Achievements (Results):** Validated a closed-loop automated sequence that successfully swapped a battery pack within 3 minutes using a specialized custom mechanical battery clamp.

#### 5. Computer Vision Battery Defect Detection System
* **Author:** Le Minh Duc (Co-Author during industrial internship).
* **Competition Context:** JAKA Robotics Industrial Internship Project & Automation Expo Exhibition.
* **Technical Objective (What):** Developed an automated conveyor system integrated with a high-speed industrial camera to detect dents, scratches, and rust on mass-produced battery cells, sorting them into pass/fail bins.
* **Engineering Methodology (How):** Collected, cleaned, and manually labeled a dataset consisting of thousands of 9V battery defect images. Trained a YOLOv8 convolutional neural network optimized for edge deployment. Executed camera calibration utilizing a checkerboard pattern and integrated ArUco fiducial tags to stream real-time spatial coordinates to the JAKA industrial robotic arm API.
* **Achievements (Results):** Demonstrated reliable operations under complex lighting conditions and exhibition environment interference, validating seamless spatial coordination between the trinitarian camera and the robotic arm without collision.

---

### DOMAIN 2: AEROSPACE & MECHANICAL SYSTEMS

#### 6. RC Airplane "Sparrow"
* **Author:** Le Minh Duc (Internal Group Collaboration).
* **Competition Context:** Johns Hopkins University Design/Build/Fly (JHU DBF) Competition Project.
* **Technical Objective (What):** Fabricated an ultra-lightweight, aerodynamic, cost-efficient fixed-wing remote-controlled aircraft prototype to perform structural load flight testing.
* **Engineering Methodology (How):** Modeled structural wing ribs, airfoils, and control surfaces (rudder, elevators, ailerons) using Onshape CAD software. Employed laser cutting to manufacture premium balsa wood components reinforced with structural carbon fiber rods. Wrapped the wings with heat-shrinkable Monokote film under elevated temperatures to achieve aerodynamic surface tension.
* **Achievements (Results):** Field testing in Baltimore, Maryland demonstrated successful takeoffs and maintained stable corridor flight profiles for 15 minutes within a 500-meter control radius.

#### 7. Aerial Videography RC Airplane
* **Author:** Le Minh Duc (Personal Research Project).
* **Competition Context:** Rural Field Operations & Aeronautical Structural Geometry Research.
* **Technical Objective (What):** Constructed a large-scale, high-payload RC aircraft focused on dampening high-frequency wing and tail vibrations to deliver fluid, vibration-free (Jello-effect free) aerial cinematography.
* **Engineering Methodology (How):** Implemented hand-drawn technical blueprints to calculate the Center of Gravity (CG) and Center of Pressure (CP). Manually hot-wire cut high-density foam blocks to form the structural wing cores. Hand-soldered and routed on-board telemetry modules, high-power Electronic Speed Controllers (ESCs), and isolated power distribution blocks.
* **Achievements (Results):** Attained exceptional longitudinal and lateral stability during headwinds, capturing sharp high-definition footage across field trials in Cu Chi, Vietnam.

#### 8. Mechanical Glider Launcher Vehicle
* **Author:** Le Minh Duc (Internal Group Collaboration).
* **Competition Context:** JHU Mechanical Engineering Freshman Competition.
* **Technical Objective (What):** Engineered a completely non-electric mechanical vehicle capable of accumulating kinetic energy via a gravity-fed ramp descent, triggering a mechanical mechanism to launch a glider over a 6-foot obstacle wall.
* **Engineering Methodology (How):** Utilized Solidworks to simulate latch-release dynamics and spring force transmission vectors. Laser-cut high-strength acrylic sheets for the vehicle chassis and machined heavy-duty wheels and low-tolerance linear guide rails using bandsaws and drill presses.
* **Achievements (Results):** Won 1st Place at the JHU MechE Freshman Competition due to a mechanism that achieved absolute repeatability, launching the glider over the barrier to a stable flight trajectory exceeding 40 feet.

---

### DOMAIN 3: DIGITAL SYSTEMS & IOT AUTOMATION

#### 9. Rubik's Cube Third-Level Hardwired Logic Solver
* **Author:** Tran Cao Cap (Makers Core Member / Technical Officer).
* **Competition Context:** Digital Systems University Capstone Project & Academic Exhibition.
* **Technical Objective (What):** Designed and realized a pure hardware computing logic circuit utilizing 7400-series discrete integrated circuits (ICs) to execute the 3x3 Rubik's Cube third-layer algorithm without any microprocessor or software code lines.
* **Engineering Methodology (How):** Performed Karnaugh Mapping (K-Map) optimization minimizing hundreds of input variables, constructed truth tables, and applied Boolean algebra to synthesize the combinational networks. Simulated schematic capture within Logisim before executing extensive point-to-point manual soldering of Flip-Flops and discrete logic gates enclosed in an acrylic 3D-printed housing.
* **Achievements (Results):** Awarded a maximum record score of 105/100 by the academic jury. The hardware successfully solved all third-layer permutations and integrated automatic error-detection visual indicators triggered by toggle switch arrays.

#### 10. "Poltergeist" Interactive Magnetic Arcade Table
* **Author:** Tran Cao Cap (Internal Group Collaboration).
* **Competition Context:** JHU MechE Freshman Lab II Exhibition.
* **Technical Objective (What):** Engineered a public cinematic-themed Arcade gaming machine where physical game pieces move autonomously across a completely sealed wooden surface with no visible mechanical mechanisms.
* **Engineering Methodology (How):** Modeled kinematic linkage structures and slider brackets in Solidworks. Developed an H-belt configured Cartesian drivetrain embedded with high-grade Neodymium permanent magnets hidden beneath the tabletop. Designed an Arduino-driven circuit to sample analog inputs from user joysticks, translating them into stepper motor step pulses.
* **Achievements (Results):** Emerged as the premier attraction at the JHU Exhibition, logging over 30 players interacting continuously for an hour, gaining outstanding feedback for industrial art design and mechanical durability.

#### 11. Automated Smart Greenhouse Telemetry System
* **Author:** Tran Cao Cap (Project Lead).
* **Competition Context:** PIFKID 2024 Innovation Competition Finals.
* **Technical Objective (What):** Engineered a modular, self-contained agricultural greenhouse monitoring system that tracks environmental telemetry (temperature, soil moisture, lux) and automates misting and grow-light relays via a synchronized web dashboard.
* **Engineering Methodology (How):** Outlined schematics and single-layer PCB layouts using EasyEDA. Manufactured the copper clad via toner-transfer thermal etching. Programmed automation loops on an ESP32 microcontroller and configured real-time telemetry data logging streams to the ERa IoT cloud platform.
* **Achievements (Results):** Secured the 2nd Runner-Up position nationwide at the PIFKID Finals. The hardware and cloud server infrastructure maintained continuous uptimes throughout the multi-day competition event without data drops or system hangs.

#### 12. Modular Scalable Smart Home System
* **Author:** Tran Cao Cap (Independent Personal Research).
* **Competition Context:** Low-cost Practical IoT Solution Development.
* **Technical Objective (What):** Developed a highly customizable smart home ecosystem allowing users to hot-plug or remove sensor/actuator modules without re-flashing the core firmware, supporting natural language voice control integration.
* **Engineering Methodology (How):** Prototyped raw wire networks on breadboards to evaluate signal latencies. Upgraded the hardware to custom PCBs integrating PCF8575 I/O expander chips over the I2C serial bus protocol. Configured Webhooks linking the ERa IoT cloud to Google Assistant via intermediate IFTTT web services.
* **Achievements (Results):** Created a scalable modular smarthome product capable of expanding up to dozens of physical relays or switches using only two physical I2C pins, achieving voice command latencies below 200ms.

---

## CHAPTER II: FOUNDATIONAL ENGINEERING MATRIX

### 1. Mechanical & Aerospace Engineering
* **CAD/CAE Modeling:** Proficiency in Solidworks or Onshape for 3D geometric assembly design, assigning kinematic constraints (revolute, slider joints) to evaluate physical collisions.
* **Robot Kinematics:** 
  * *Forward Kinematics:* Resolving end-effector coordinates based on known joint angular inputs.
  * *Inverse Kinematics (IK):* Crucial for quadrupeds and robotic arms. Given target coordinates ($X, Y, Z$) in 3D space, trigonometric matrices calculate the necessary joint angles for hip and knee servos.
* **Aerodynamics:** For fixed-wing flight, mastering Bernoulli’s principle and the generation of lift via upper/lower wing pressure differentials. Aligning Center of Gravity (CG) and Center of Pressure (CP) is required to ensure longitudinal flight stability.
* **Fluid Substrate Mechanics:** For mud-traversing quadrupeds, distribution of pressure is governed by:
$$\text{Pressure} = \frac{\text{Force}}{\text{Area}}$$
Varying the contact area ($A$) via mechanical linkages dynamically scales substrate shear resistance, preventing vacuum adhesion and deep sinking.

### 2. Electrical & Electronics Engineering
* **PCB Architecture:** Utilizing EasyEDA or Altium to compute trace widths matching current capacities using Joule’s Law to prevent thermal failures. Strategic placement of decoupling capacitors close to IC power pins suppresses high-frequency power rail noise. Isolating Digital Ground from Analog Ground paths prevents inductive motor back-EMF spikes from destabilizing digital logic states.
* **Power Distribution Blocks:** Multi-joint robotic actuators draw intense peak currents during initial torque spikes. Implementing parallel multi-channel buck topologies with reverse-current and voltage sag protection maintains fixed $5\text{V}$ or $3.3\text{V}$ rails for the microcontrollers.
* **Hardware Interfacing Bus Protocols:**
  * *UART:* Point-to-point asynchronous serial connection utilizing TX/RX paths. Requires pre-synchronized baudrates.
  * *I2C:* Synchronous 2-wire bus (SDA, SCL) using open-drain topologies with external pull-up resistors. Allows master microcontrollers to address up to 128 slave IC devices (such as PCF8575 expanders) concurrently over a single pair of physical pins.

### 3. Digital Systems & Logic Synthesis
* **Boolean Algebra & Karnaugh Mapping (K-Map):** Graphical reduction methods used to minimize complex logic equations into simplified Sum-of-Products (SOP) forms. This process reduces physical 7400-series gate counts, minimizes propagation delays, and avoids logic race conditions.
* **Finite State Machine (FSM) Design:** Formulating synchronous systems using combinational gate networks interfaced with sequential memory storage elements (D Flip-Flops). Driven by a centralized hardware clock, this framework automates rule-based calculations (like Rubik’s solvers) directly via physical silicon state transitions, rendering the system immune to memory allocation or software crashes.

### 4. Computer Science & Computer Vision
* **YOLOv8 Neural Architectures:** Single-stage real-time object detection CNN that predicts bounding boxes and class probabilities directly from input tensors. Involves image normalization, dataset annotation via Roboflow, and converting raw weights (`.pt` to `.engine`/`.onnx`) for high-throughput edge deployment.
* **Pose Estimation & Spatial Mathematics:** 
  * *Camera Calibration:* Computing intrinsic matrices and distortion coefficients to correct lens distortion.
  * *ArUco Markers:* Utilizing Perspective-n-Point (PnP) algorithms to extract 3D rotation and translation matrices from binary square fiducials. This translates screen pixels into metric coordinates ($X, Y, Z$) for high-accuracy robotic interception.
* **Robot Operating System (ROS):** Distributed multi-process middleware framework. Manages distinct hardware operations as independent "Nodes" communicating via a Publish/Subscribe messaging paradigm over dedicated "Topics", allowing simultaneous AI computation to interface directly with mechanical actuators.

---

## CHAPTER III: ISEF & VISEF COMPETITION MANDATE

### 1. Structural Paradigm
* **REGENERON ISEF:** The premier global pre-college science and engineering fair organized by the Society for Science. It prioritizes independent research rigor, academic integrity, and scalable solutions addressing real-world problems.
* **VISEF:** The official national-level scientific research tournament hosted annually by Vietnam's Ministry of Education and Training (MoET). It is the sole legitimate selection pipeline for Vietnamese delegates entering international ISEF brackets.

### 2. Judging Criteria for Engineering Projects
Evaluations are based on a 100% point scale across these indicators:
* **Research Problem / Engineering Goal (20%):** Clarity of the real-world problem being addressed. The target objective must be clearly defined and offer practical utility to societal or industrial fields.
* **Design and Methodology (20%):** Adherence to the Engineering Design Process (EDP). A thorough Literature Review must be presented to validate the technical advantages and novelty over existing state-of-the-art market alternatives.
* **Execution, Testing, and Data Logging (20%):** System prototypes must undergo verification in varied field environments. Data logging must capture sufficient sample sizes to validate statistical stability. Failure analysis and subsequent iterations (Redesign loops) must be meticulously documented.
* **Creativity (20%):** Originality of the engineering solution. Project innovations (e.g., executing logic completely in hardwired circuitry or transferring platypus biological features into robotic legs) must demonstrate clear creative leaps.
* **Presentation & Interview Defense (20%):** Scientific poster design must be structured and easy to read. Students must demonstrate complete mastery of their domain, defending their engineering choices under rigorous cross-examination by an expert academic jury. For international brackets, this defense must be delivered fluently in technical English.

### 3. Step-by-Step Advancement Workflow
* **Step 1: Ideation & Literature Review:** Identify systemic flaws in current systems. Review academic journals and patent indexes to locate a technological gap open for optimization.
* **Step 2: Empirical R&D via EDP:** Create CAD assets, execute PCB fabrications, and develop core algorithms. Execute continuous iterative cycles of fabrication, testing, error telemetry measurement, and design optimization.
* **Step 3: Scientific Review Committee (SRC) Compliance:** Secure explicit approvals by submitting mandatory compliance folders (Form 1, Form 1A, Form 1B). Projects featuring high-voltage electrical rails, industrial lasers, or hazardous chemical configurations require specialized laboratory supervisor sign-offs.
* **Step 4: Technical Research Paper Generation:** Draft an engineering manuscript (maximum 20 pages) structured as follows: Abstract (under 250 words), Introduction, Existing Solution Limitations, Proposed Technical Architecture (block diagrams, schematics, algorithmic flowcharts), Empirical Results & Data Analysis, Conclusion, and Future Scope.
* **Step 5: Local Bracket Elimination:** Compete and secure a First Prize (Giải Nhất) at the institutional and Provincial/Municipal tiers to receive official delegate selection for the national finals.
* **Step 6: National VISEF Final Rounds & Team Selection:** Present and defend the project at the national VISEF finals to achieve a National First Prize. High-ranking projects aiming for international selection must clear a specialized English-only defense interview chaired by a MoET-appointed expert panel to secure an official slot on the national team representing Vietnam at the REGENERON ISEF Global Finals in the United States.
``

---

### Prompt 33

``text
let the llama learn the file LHP_MAKERS_AI_TRAINING
``

---

### Prompt 34

``text
Act as a professional frontend developer. I need you to write the HTML code (to be inserted into the About Us subpage of index.html) and corresponding CSS/Tailwind CSS styling for a "Meet Our Team" section. 

The section presents our team members as digital rectangular ID cards based on the following structured data.

### DESIGN REQUIREMENTS:
1. Layout: Use a responsive CSS Grid or Flexbox layout (1 column on mobile, 2-3 columns on tablet, 4 columns on desktop) so all cards are aligned perfectly.
2. Card Structure: Each card must look like a futuristic/modern rectangular ID Card containing:
   - A circular profile image (Avatar) at the top or left side. 
   - Image Source Path: The image filename for each person is their full name written in lowercase Vietnamese without spaces or accents (e.g., src="images/leminhduc.jpg", src="images/nguyenphuockhang.jpg", etc.).
   - Text fields clearly labeled or styled: Name, Maker ID, Position, Class, Date of Birth, Focus Areas, and a Quote.
3. Role-Based Color Coding (Glow/Border Effects):
   - Founder / Co-Founder: Premium Yellow glow/border effect (`#FFD700`).
   - Facilitator: Energetic Red glow/border effect (`#FF4D4D`).
   - Maker: High-tech Blue glow/border effect (`#00D2FF`).
4. Styling Style: Modern, clean, tech-inspired (dark mode background preferred to make the neon glow effects stand out). Use clear typography so fields like Maker ID and Position are easily readable.

### TEAM MEMBERS DATA:

[Card 1 - Founder (Yellow Effect)]
- Name: Lê Minh Đức
- Avatar Image: images/leminhduc.png (or .jpg)
- Maker ID: MKS-001
- Position: Founder
- Class: CT1 2024
- Date of Birth: 29/01/2006
- Focus Areas: Mechanical Engineering, Electrical Engineering, !Computer Science
- Quote: "I swear it worked 5 minutes ago."

[Card 2 - Co-Founder (Yellow Effect)]
- Name: Nguyễn Phước Khang
- Avatar Image: images/nguyenphuockhang.png
- Maker ID: MKS-002
- Position: Co-Founder
- Class: CL2 2025
- Date of Birth: 16/12/2007
- Focus Areas: Robotics, Electrical Engineering, Entrepreneurship
- Quote: "Ever tried, ever failed. No matter. Try again, fail again. Fail better."

[Card 3 - Co-Founder (Yellow Effect)]
- Name: Dương Bình An
- Avatar Image: images/duongbinhan.png
- Maker ID: MKS-003
- Position: Co-Founder
- Class: CA1 2025
- Date of Birth: 27/09/2007
- Focus Areas: Aerospace, Robotics, Diplomacy, Education
- Quote: “If you don’t make the best of your time, you don’t deserve a single extra second.”

[Card 4 - Co-Founder (Yellow Effect)]
- Name: Trần Cao Cấp
- Avatar Image: images/trancaocap.png
- Maker ID: MKS-004
- Position: Co-Founder
- Class: CTIN 2026
- Date of Birth: 09/03/2008
- Focus Areas: Robotics, UAVs, 3D Printing
- Quote: “Prow scuttle parrel provost Sail ho shrouds spirits boom mizzenmast yardarm.”

[Card 5 - Facilitator (Red Effect)]
- Name: Đoàn Quang Phước Thịnh
- Avatar Image: images/doanquangphuocthinh.png
- Maker ID: MKS-042
- Position: Facilitator
- Class: CA3 2028
- Date of Birth: 27/02/2010
- Focus Areas: Robotics, Electrical Engineering, Language
- Quote: “You didn’t come this far to only come this far.”

[Card 6 - Maker (Blue Effect)]
- Name: Trần Đức Hoàn
- Avatar Image: images/tranduchoan.png
- Maker ID: MKS-034
- Position: Maker
- Class: CT2 2028
- Date of Birth: 25/11/2010
- Focus Areas: Maths, Dynamics engineering, PCB design
- Quote: “That one day, we'll look back at where we started and be amazed by how far we've come.”

[Card 7 - Maker (Blue Effect)]
- Name: Trương Phước Duy
- Avatar Image: images/truongphuocduy.png
- Maker ID: MKS-035
- Position: Maker
- Class: CT2 2028
- Date of Birth: 30/09/2010
- Focus Areas: Artificial Intelligence, Electrical Engineering, Math
- Quote: “You are Asian not B-sian.”

[Card 8 - Maker (Blue Effect)]
- Name: Nguyễn Đỗ Khánh Nhật
- Avatar Image: images/nguyendokhanhnhat.png
- Maker ID: MKS-043
- Position: Maker
- Class: CĐIA 2028
- Date of Birth: 21/01/2010
- Focus Areas: Mechanical Engineering, Cars, Manchester United
- Quote: “The only limits are the ones you refuse to overcome, siuuuu.”

Please provide clean, semantic HTML code and modern CSS (or Tailwind CSS if specified) that I can immediately paste into my project.
``

---

### Prompt 35

``text
Act as a professional frontend developer. I need you to write the HTML code (to be inserted into the About Us subpage of index.html) and corresponding CSS/Tailwind CSS styling for a "Meet Our Team" section. 

The section presents our team members as digital rectangular ID cards based on the following structured data.

### DESIGN REQUIREMENTS:
1. Layout: Use a responsive CSS Grid or Flexbox layout (1 column on mobile, 2-3 columns on tablet, 4 columns on desktop) so all cards are aligned perfectly.
2. Card Structure: Each card must look like a futuristic/modern rectangular ID Card containing:
   - A circular profile image (Avatar) at the top or left side. 
   - Image Source Path: The image filename for each person is their full name written in lowercase Vietnamese without spaces or accents (e.g., src="images/leminhduc.jpg", src="images/nguyenphuockhang.jpg", etc.).
   - Text fields clearly labeled or styled: Name, Maker ID, Position, Class, Date of Birth, Focus Areas, and a Quote.
3. Role-Based Color Coding (Glow/Border Effects):
   - Founder / Co-Founder: Premium Yellow glow/border effect (`#FFD700`).
   - Facilitator: Energetic Red glow/border effect (`#FF4D4D`).
   - Maker: High-tech Blue glow/border effect (`#00D2FF`).
4. Styling Style: Modern, clean, tech-inspired (dark mode background preferred to make the neon glow effects stand out). Use clear typography so fields like Maker ID and Position are easily readable.

### TEAM MEMBERS DATA:

[Card 1 - Founder (Yellow Effect)]
- Name: Lê Minh Đức
- Avatar Image: images/leminhduc.png (or .jpg)
- Maker ID: MKS-001
- Position: Founder
- Class: CT1 2024
- Date of Birth: 29/01/2006
- Focus Areas: Mechanical Engineering, Electrical Engineering, !Computer Science
- Quote: "I swear it worked 5 minutes ago."

[Card 2 - Co-Founder (Yellow Effect)]
- Name: Nguyễn Phước Khang
- Avatar Image: images/nguyenphuockhang.png
- Maker ID: MKS-002
- Position: Co-Founder
- Class: CL2 2025
- Date of Birth: 16/12/2007
- Focus Areas: Robotics, Electrical Engineering, Entrepreneurship
- Quote: "Ever tried, ever failed. No matter. Try again, fail again. Fail better."

[Card 3 - Co-Founder (Yellow Effect)]
- Name: Dương Bình An
- Avatar Image: images/duongbinhan.png
- Maker ID: MKS-003
- Position: Co-Founder
- Class: CA1 2025
- Date of Birth: 27/09/2007
- Focus Areas: Aerospace, Robotics, Diplomacy, Education
- Quote: “If you don’t make the best of your time, you don’t deserve a single extra second.”

[Card 4 - Co-Founder (Yellow Effect)]
- Name: Trần Cao Cấp
- Avatar Image: images/trancaocap.png
- Maker ID: MKS-004
- Position: Co-Founder
- Class: CTIN 2026
- Date of Birth: 09/03/2008
- Focus Areas: Robotics, UAVs, 3D Printing
- Quote: “Prow scuttle parrel provost Sail ho shrouds spirits boom mizzenmast yardarm.”

[Card 5 - Facilitator (Red Effect)]
- Name: Đoàn Quang Phước Thịnh
- Avatar Image: images/doanquangphuocthinh.png
- Maker ID: MKS-042
- Position: Facilitator
- Class: CA3 2028
- Date of Birth: 27/02/2010
- Focus Areas: Robotics, Electrical Engineering, Language
- Quote: “You didn’t come this far to only come this far.”

[Card 6 - Maker (Blue Effect)]
- Name: Trần Đức Hoàn
- Avatar Image: images/tranduchoan.png
- Maker ID: MKS-034
- Position: Maker
- Class: CT2 2028
- Date of Birth: 25/11/2010
- Focus Areas: Maths, Dynamics engineering, PCB design
- Quote: “That one day, we'll look back at where we started and be amazed by how far we've come.”

[Card 7 - Maker (Blue Effect)]
- Name: Trương Phước Duy
- Avatar Image: images/truongphuocduy.png
- Maker ID: MKS-035
- Position: Maker
- Class: CT2 2028
- Date of Birth: 30/09/2010
- Focus Areas: Artificial Intelligence, Electrical Engineering, Math
- Quote: “You are Asian not B-sian.”

[Card 8 - Maker (Blue Effect)]
- Name: Nguyễn Đỗ Khánh Nhật
- Avatar Image: images/nguyendokhanhnhat.png
- Maker ID: MKS-043
- Position: Maker
- Class: CĐIA 2028
- Date of Birth: 21/01/2010
- Focus Areas: Mechanical Engineering, Cars, Manchester United
- Quote: “The only limits are the ones you refuse to overcome, siuuuu.”

Please provide clean, semantic HTML code and modern CSS (or Tailwind CSS if specified) that I can immediately paste into my project.
``

---

### Prompt 36

``text
The card structure and layout are perfect! Now, please update the HTML code to correctly display the member profile images (avatars) inside a circular frame on each ID card. 

Please follow these exact image path configurations and styling requirements:

### 1. AVATAR STYLING SPECIFICATIONS
- Replace the current image placeholder or silhouette with an `<img>` tag.
- The avatar image MUST be rendered inside a perfect circle (use Tailwind classes like `w-24 h-24 rounded-full object-cover` or adjusted sizing that fits your layout neatly).
- Center the circular avatar appropriately at the top or side portion of each rectangular ID card.

### 2. EXACT IMAGE SOURCE PATHS (Vietnamese, lowercase, no spaces, no accents):
Update the `src` attribute for each member's card precisely as listed below:

- **Lê Minh Đức:** `src="images/leminhduc.png"` (or `.jpg`)
- **Nguyễn Phước Khang:** `src="images/nguyenphuockhang.png"` (or `.jpg`)
- **Dương Bình An:** `src="images/duongbinhan.png"` (or `.jpg`)
- **Trần Cao Cấp:** `src="images/trancaocap.png"` (or `.jpg`)
- **Trần Đức Hoàn:** `src="images/tranduchoan.png"` (or `.jpg`)
- **Trương Phước Duy:** `src="images/truongphuocduy.png"` (or `.jpg`)
- **Đoàn Quang Phước Thịnh:** `src="images/doanquangphuocthinh.png"` (or `.jpg`)
- **Nguyễn Đỗ Khánh Nhật:** `src="images/nguyendokhanhnhat.png"` (or `.jpg`)

Please output the revised HTML section code with these image sources embedded. If you use a different image folder path (like just "leminhduc.jpg" without the "images/" prefix), please let me know, but keep the exact filenames intact.
``

---

### Prompt 37

``text
The images are still not appearing because you are styling empty <div> tags with `background-image` without explicit width/height dimensions in the layout, causing them to collapse to 0px. 

Please fix this by completely refactoring the avatar section on EVERY card to use a semantic `<img>` tag instead. Update the code strictly as follows:

1. Locate the avatar container in each card.
2. Replace the empty `<div>` or style-based background with this exact HTML structure:
   <div class="w-24 h-24 rounded-full overflow-hidden border-2 border-inherit mx-auto mb-4 flex-shrink-0">
       <img src="images/FILENAME.png" alt="Member Name" class="w-full h-full object-cover">
   </div>

3. Ensure the `src` attribute maps correctly to the filenames exactly as I provided:
   - Lê Minh Đức: src="images/leminhduc.png"
   - Nguyễn Phước Khang: src="images/nguyenphuockhang.png"
   - Dương Bình An: src="images/duongbinhan.png"
   - Trần Cao Cấp: src="images/trancaocap.png"
   - Trần Đức Hoàn: src="images/tranduchoan.png"
   - Trương Phước Duy: src="images/truongphuocduy.png"
   - Đoàn Quang Phước Thịnh: src="images/doanquangphuocthinh.png"
   - Nguyễn Đỗ Khánh Nhật: src="images/nguyendokhanhnhat.png"

Please output the complete, fixed HTML block for the About Us section now.
``

---

### Prompt 38

``text
Act as a senior frontend developer. I need to add an infinite horizontal scrolling image carousel (marquee effect) at the very bottom of the "Curriculum" section (or the bottom of the page) in my index.html file.

Please generate clean HTML and Tailwind CSS code based on the following specifications:

### 1. IMAGES TO INCLUDE IN THE CAROUSEL:
The horizontal row must contain the following images in order, and the sequence should loop seamlessly:
- ew3, ew4, ew5, ew6, ew7
- 3d3, 3d4, 3d5
*(Assume the file paths are "images/ew3.png", "images/ew4.png", etc. Use proper image tags).*

### 2. CORE BEHAVIOR & EFFECTS:
- Continuous Infinite Scroll: The images must move continuously from right to left in a perfect seamless loop.
- Hover-to-Pause Effect: When a user hovers the mouse cursor over any part of this moving horizontal row, the animation must immediately pause smoothly. When the mouse leaves, the scrolling resumes.
- Image Styling: Each image should have a consistent height (e.g., h-24 or h-32), rounded corners (`rounded-lg`), and a subtle shadow or clean tech border that matches our dashboard style.

### 3. TECHNICAL IMPLEMENTATION (Tailwind CSS & Pure CSS preferred):
- Create the marquee layout by duplicating the image track array inside a container with `overflow-hidden` and `flex` to ensure there are no gaps or jumps when the animation loops.
- Define a custom Tailwind animation keyframe for the scroll translation if needed, or provide the exact CSS `<style>` block to inject into the HTML file for the `@keyframes marquee` rule.
- Example structure to achieve hover-pause:
  `.marquee-track:hover { animation-play-state: paused; }`

Please provide the complete, self-contained HTML component code along with any required custom CSS animation classes so I can easily drop it straight into the bottom of my index.html.
``

---

### Prompt 39

``text
Please implement the infinite horizontal scrolling image carousel directly into the bottom of the "Curriculum" section inside the `index.html` file. 

Follow these exact implementation details using Tailwind CSS classes and custom CSS styles:

### 1. IMAGE CAROUSEL DATA & SETUP
- Create an infinite horizontal marquee row at the very bottom of the Curriculum section.
- The carousel must feature these images in order: `ew3`, `ew4`, `ew5`, `ew6`, `ew7`, `3d3`, `3d4`, `3d5`.
- Assuming the images are located in the "images" folder, their source paths must be:
  `images/ew3.png`, `images/ew4.png`, `images/ew5.png`, `images/ew6.png`, `images/ew7.png`, `images/3d3.png`, `images/3d4.png`, `images/3d5.png`
- Duplicate this sequence inside the moving track container to guarantee a smooth, seamless loop without any blank spaces.

### 2. CORE MOTION & HOVER ACTION
- **Infinite Scrolling:** The track container must continuously slide horizontally from right to left smoothly.
- **Hover-to-Pause Effect:** When a user hovers the mouse pointer over any moving image in this track, the scroll animation must immediately and smoothly pause. It should resume moving instantly as soon as the mouse leaves the area.
- **Image Styling:** Set a consistent height for all images (e.g., `h-24` or `h-32`), add slightly rounded corners (`rounded-lg`), and ensure they don't look distorted (`object-cover`).

### 3. CLEAN TECHNICAL INTEGRATION (Tailwind CSS + Custom Style CSS)
- Wrap the layout inside an outer container with `overflow-hidden w-full`.
- Use a `<style>` block containing custom keyframe definitions for the infinite scrolling animation so everything remains pure, highly efficient, and lightweight without loading extra JavaScript plugins.
- Use the following rule to safely ensure the hover-pause functionality functions perfectly:
  `.marquee-track:hover { animation-play-state: paused; }`

Please provide the exact HTML and CSS block that I can paste cleanly right into the bottom of my index.html Curriculum section now.
``

---

### Prompt 40

``text
The infinite scrolling animation and hover-to-pause effect are working beautifully! Now, please make a small adjustment to make the images larger and more prominent.

Please update the code inside `index.html` with the following image size modifications:

1. **Increase Image Dimensions:**
   - Change the height of the images in the marquee track to a larger size (e.g., increase from the current size to `h-40` or `h-48`, approximately 160px to 192px tall).
   - Ensure the widths adjust proportionally so the images do not look stretched or squished (`object-cover` or `object-contain`).

2. **Maintain Layout and Effects:**
   - Keep the continuous, seamless infinite loop moving from right to left exactly as it is.
   - Keep the hover-to-pause functionality (`animation-play-state: paused`) intact.
   - Adjust the spacing between images (`gap-6` or `gap-8`) so they have enough breathing room now that they are bigger.

Please output just the updated HTML/CSS block for this marquee carousel section so I can replace the previous version in my file.
``

---

### Prompt 41

``text
Please completely rewrite the "About Us" section directly inside my `index.html` file. The current layout breaks or distorts when real images are inserted. You must use a bulletproof Tailwind CSS grid structure to ensure the images and text blocks remain perfectly aligned.

### 1. LAYOUT & CARD STRUCTURE REQUIREMENT
- Section Container: Use a responsive grid layout (`grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`).
- Individual ID Cards: Each card must be a clean, vertical rectangle with a dark background (`bg-zinc-950` or `bg-slate-900`) and structured padding.
- Color Effects (Glow & Borders):
  * Founder & Co-Founder: Gold/Yellow glow and border (`border-yellow-500 shadow-[0_0_15px_rgba(234,179,8,0.3)]`).
  * Facilitator: Red glow and border (`border-red-500 shadow-[0_0_15px_rgba(239,68,68,0.3)]`).
  * Maker: Blue glow and border (`border-blue-500 shadow-[0_0_15px_rgba(59,130,246,0.3)]`).

### 2. ANTI-DISTORTION CIRCULAR AVATAR STRUCTURE (CRITICAL)
Every member card's avatar block MUST use this exact HTML/Tailwind implementation to prevent image collapsing or stretching:
```html
<div class="w-24 h-24 mx-auto mb-4 rounded-full overflow-hidden flex-shrink-0 border-2 border-inherit relative">
    <img src="images/FILENAME.png" alt="Member Name" class="w-full h-full object-cover block">
</div>
``

---

### Prompt 42

``text
Please completely rewrite the "About Us" section directly inside my `index.html` file. The current layout breaks or distorts when real images are inserted. You must use a bulletproof Tailwind CSS grid structure to ensure the images and text blocks remain perfectly aligned.

### 1. LAYOUT & CARD STRUCTURE REQUIREMENT
- Section Container: Use a responsive grid layout (`grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`).
- Individual ID Cards: Each card must be a clean, vertical rectangle with a dark background (`bg-zinc-950` or `bg-slate-900`) and structured padding.
- Color Effects (Glow & Borders):
  * Founder & Co-Founder: Gold/Yellow glow and border (`border-yellow-500 shadow-[0_0_15px_rgba(234,179,8,0.3)]`).
  * Facilitator: Red glow and border (`border-red-500 shadow-[0_0_15px_rgba(239,68,68,0.3)]`).
  * Maker: Blue glow and border (`border-blue-500 shadow-[0_0_15px_rgba(59,130,246,0.3)]`).

### 2. ANTI-DISTORTION CIRCULAR AVATAR STRUCTURE (CRITICAL)
Every member card's avatar block MUST use this exact HTML/Tailwind implementation to prevent image collapsing or stretching:
```html
<div class="w-24 h-24 mx-auto mb-4 rounded-full overflow-hidden flex-shrink-0 border-2 border-inherit relative">
    <img src="images/FILENAME.png" alt="Member Name" class="w-full h-full object-cover block">
</div>
``

---

### Prompt 43

``text
Act as an expert frontend developer. Please directly update/rewrite ONLY the "Library" section inside my `index.html` file using Tailwind CSS. 

CRITICAL CONSTRAINT: You MUST preserve the EXACT capitalization, symbols, spacing, and string characters for the Topic Names and Filenames provided below. Do NOT auto-correct, normalize, or alter them in any way.

### 1. LAYOUT & IMAGES STRUCTURAL SPECIFICATIONS
- **Row Layout:** For each item, use a split container: `flex flex-col md:flex-row justify-between items-center gap-6 border-b border-zinc-800 py-8`.
- **Left Side (Text Column):** Contains the Topic Name (Tên đề tài) exactly as written.
- **Right Side (Images Column):** Contains exactly 2 images arranged side-by-side using a grid layout: `grid grid-cols-2 gap-4 flex-shrink-0`.
- **Anti-Distortion Image Frame Rule:** Each image must be wrapped properly and use `object-cover` with `flex-shrink-0` to guarantee it never stretches, squeezes, or collapses to 0px:
  ```html
  <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-700 bg-zinc-900 flex-shrink-0">
      <img src="images/FILENAME.png" alt="Project Image" class="w-full h-full object-cover block">
  </div>
2. EXACT DATA MAPPING TO GENERATE (12 ITEMS):
You must use these exact strings for the topic names and image filenames (append .png to the filenames):

Topic: Quadruped Robot Model (Prototype 1)

Left side text: Quadruped Robot Model (Prototype 1)

Right side images: images/quadprot1_1.png and images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2)

Left side text: Quadruped Robot Model (Prototype 2)

Right side images: images/quadprot2_1.png and images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2)

Left side text: Automated Drone Battery Swapping Station (Prototype 2)

Right side images: images/dronebatswap_1.png and images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1)

Left side text: Automated Drone Battery Swapping Station (Prototype 1)

Right side images: images/dronebat1_1.png and images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System

Left side text: Computer Vision Battery Defect Detection & Sorting System

Right side images: images/batdefdect_1.png and images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane

Left side text: "Sparrow" Remote-Controlled Airplane

Right side images: images/sparrowairplane_1.png and images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane

Left side text: Remote-Controlled Aerial Videography Airplane

Right side images: images/airplane_1.png and images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle

Left side text: Mechanical Glider Launcher Vehicle

Right side images: images/glider_1.png and images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver

Left side text: Rubik's Cube Third-Level Hardwired Logic Solver

Right side images: images/rubik_1.png and images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table

Left side text: "Poltergeist" Interactive Magnetic Arcade Table

Right side images: images/arcade_1.png and images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System

Left side text: Automated Smart Greenhouse Telemetry System

Right side images: images/greenhouse_1.png and images/greenhouse_2.png

Topic: Modular Scalable Smart Home System

Left side text: Modular Scalable Smart Home System

Right side images: images/smarthome_1.png and images/smarthome_2.png
``

---

### Prompt 44

``text
add directly those pictures to the library according to each abstract and image i had said
``

---

### Prompt 45

``text
Act as an expert frontend developer. I need to make two precise rollbacks and design adjustments directly inside my `index.html` file for the "Library" and "About Us" sections. 

Please carefully implement the instructions below:

---

### 1. "LIBRARY" SECTION: REVERT STRUCTURE & INSERT IMAGES UNDER ABSTRACT
- **Revert Layout:** Completely restore the original vertical structure and design layout of the Library entries as they were initially. Do NOT use the split-screen left/right column layout anymore.
- **Image Placement:** For each of the 12 project rows, leave the title and text fields exactly as they originally were. The ONLY change is to insert the 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of that project.
- **Image Container Styling:** Wrap the 2 images in a clean row container using Tailwind:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover">
      </div>
  </div>
EXACT IMAGE MAPPING FOR EACH ENTRY (Preserve exact titles):
Quadruped Robot Model (Prototype 1) -> Beneath abstract, add: images/quadprot1_1.png and images/quadprot1_2.png

Quadruped Robot Model (Prototype 2) -> Beneath abstract, add: images/quadprot2_1.png and images/quadprot2_2.png

Automated Drone Battery Swapping Station (Prototype 2) -> Beneath abstract, add: images/dronebatswap_1.png and images/dronebatswap_2.png

Automated Drone Battery Swapping Station (Prototype 1) -> Beneath abstract, add: images/dronebat1_1.png and images/dronebat1_2.png

Computer Vision Battery Defect Detection & Sorting System -> Beneath abstract, add: images/batdefdect_1.png and images/batdefdect_2.png

"Sparrow" Remote-Controlled Airplane -> Beneath abstract, add: images/sparrowairplane_1.png and images/sparrowairplane_2.png

Remote-Controlled Aerial Videography Airplane -> Beneath abstract, add: images/airplane_1.png and images/airplane_2.png

Mechanical Glider Launcher Vehicle -> Beneath abstract, add: images/glider_1.png and images/glider_2.png

Rubik's Cube Third-Level Hardwired Logic Solver -> Beneath abstract, add: images/rubik_1.png and images/rubik_2.png

"Poltergeist" Interactive Magnetic Arcade Table -> Beneath abstract, add: images/arcade_1.png and images/arcade_2.png

Automated Smart Greenhouse Telemetry System -> Beneath abstract, add: images/greenhouse_1.png and images/greenhouse_2.png

Modular Scalable Smart Home System -> Beneath abstract, add: images/smarthome_1.png and images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE INDIVIDUAL AVATARS
Remove Images: Go through all member ID cards in the About Us section and completely remove/delete the avatar image block (the circular <img> tag and its parent circle container) from every card.

Keep Everything Else: Keep the entire text layout, typography, and card grid exactly intact. Ensure fields like Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes remain perfectly displayed.

Keep Role Borders: Maintain the role-based glow and border color system:

Founder & Co-Founder: Gold/Yellow border/glow

Facilitator: Red border/glow

Maker: Blue border/glow
``

---

### Prompt 46

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
``

---

### Prompt 47

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
``

---

### Prompt 48

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
``

---

### Prompt 49

``text
proceed
``

---

### Prompt 50

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
``

---

### Prompt 51

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
``

---

### Prompt 52

``text
Act as an expert frontend developer. Please directly modify and rewrite the "Library" and "About Us" sections inside my existing `index.html` file according to the following strict layout adjustment and rollback requirements.

---

### 1. "LIBRARY" SECTION: ROLLBACK TO ORIGINAL LAYOUT & INSERT IMAGES UNDER ABSTRACT
- **Direct Layout Reversion:** Completely undo the split left/right column structure. Fully restore the original vertical design layout of the Library rows exactly as it was initially.
- **Image Insertion Point:** Keep all titles and typography untouched. The ONLY modification is to insert exactly 2 specified project images side-by-side **directly beneath the Abstract/Description text block** of each item.
- **Robust Image Row Grid:** Use a simple flex container that flows naturally underneath the text without breaking the original layout wrapper:
  ```html
  <div class="flex gap-4 mt-4 flex-wrap">
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_1.png" alt="Project detail 1" class="w-full h-full object-cover block">
      </div>
      <div class="w-32 h-24 md:w-40 md:h-28 rounded-lg overflow-hidden border border-zinc-800 bg-zinc-900 flex-shrink-0">
          <img src="images/IMAGE_2.png" alt="Project detail 2" class="w-full h-full object-cover block">
      </div>
  </div>
PRESERVE EXACT TOPIC STRINGS & IMAGE FILENAMES:
Topic: Quadruped Robot Model (Prototype 1) -> Add beneath abstract: images/quadprot1_1.png & images/quadprot1_2.png

Topic: Quadruped Robot Model (Prototype 2) -> Add beneath abstract: images/quadprot2_1.png & images/quadprot2_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 2) -> Add beneath abstract: images/dronebatswap_1.png & images/dronebatswap_2.png

Topic: Automated Drone Battery Swapping Station (Prototype 1) -> Add beneath abstract: images/dronebat1_1.png & images/dronebat1_2.png

Topic: Computer Vision Battery Defect Detection & Sorting System -> Add beneath abstract: images/batdefdect_1.png & images/batdefdect_2.png

Topic: "Sparrow" Remote-Controlled Airplane -> Add beneath abstract: images/sparrowairplane_1.png & images/sparrowairplane_2.png

Topic: Remote-Controlled Aerial Videography Airplane -> Add beneath abstract: images/airplane_1.png & images/airplane_2.png

Topic: Mechanical Glider Launcher Vehicle -> Add beneath abstract: images/glider_1.png & images/glider_2.png

Topic: Rubik's Cube Third-Level Hardwired Logic Solver -> Add beneath abstract: images/rubik_1.png & images/rubik_2.png

Topic: "Poltergeist" Interactive Magnetic Arcade Table -> Add beneath abstract: images/arcade_1.png & images/arcade_2.png

Topic: Automated Smart Greenhouse Telemetry System -> Add beneath abstract: images/greenhouse_1.png & images/greenhouse_2.png

Topic: Modular Scalable Smart Home System -> Add beneath abstract: images/smarthome_1.png & images/smarthome_2.png

2. "ABOUT US" SECTION: REMOVE ALL AVATAR IMAGES
Remove Image Containers: Scan through all member cards in the About Us section and completely remove/delete the circular avatar image block (the <img> tag and its parent wrapper <div>) from every single card.

Preserve Text & Layout: Do NOT touch the text layouts or alignment. Keep Name, Maker ID, Position, Class, DOB, Focus Areas, and Quotes perfectly visible and formatted within the grid cards.

Preserve Glow Borders: Maintain the exact role-based card border colors and glow shadows:

Founder & Co-Founder: Gold/Yellow glow border

Facilitator: Red glow border

Maker: Blue glow border

Please rewrite and output the complete, corrected code segments directly applicable to my index.html file now. Ensure no fields overflow and all Tailwind syntax is perfectly preserved.
just edit the html, css,javascript and json file to change it
``

---

### Prompt 53

``text
share all this prompt to my friend by link
``

---

### Prompt 54

``text
where is that button just compress all the prompt to a file ỏ pdf in the folder pls
``

---

### Prompt 55

``text
for user prompt just highlight it for me pls
``

---

### Prompt 56

``text
i need all the conversation and put that file in RMIT TECH CAMP 2026 FOLDER
``

---

### Prompt 57

``text
create a full conversation history in RMIT TECH CAMP 2026 FOLDER. it's gonna contain all my prompts and all your response
``

---

### Prompt 58

``text
wwhy i cant see my prompts
``

---

### Prompt 59

``text
put that in the RMIT TECH CAMP 2026 FOLDER
``

---

### Prompt 60

``text
but i didn't see my prompts just see your ans
``

---

### Prompt 61

``text
pls create another file in rmit tech camp 2026 folder which contain only my prompts(only user prompts) thank you
``

---

