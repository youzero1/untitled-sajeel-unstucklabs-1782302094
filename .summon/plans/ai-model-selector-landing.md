---
status: pending
title: AI Model Selector Landing Page
---

# AI Model Selector Landing Page

A dark-themed landing page showcasing an AI chat interface with an interactive model selector dropdown. Based on the provided screenshot.

## Steps

1. **Set up global styles** in /app/src/styles/global.css
   - Ensure `@import "tailwindcss";` is at the top
   - Add a dark background CSS variable or base body style

2. **Create a ModelBadge component** at /app/src/components/ModelBadge.tsx
   - Accepts a `type` prop: "advanced" | "balanced" | "fastest"
   - "Advanced" badge: dark purple/indigo background, star icon (★), purple-tinted text
   - "Balanced" badge: dark teal/green background, scales icon (⚖), teal text
   - "Fastest" badge: dark teal background, lightning bolt icon (⚡), teal text
   - Rounded pill shape with small padding

3. **Create a ModelSelectorDropdown component** at /app/src/components/ModelSelectorDropdown.tsx
   - Displays a list of AI models:
     - GPT 5.5 Pro (OpenAI) — Advanced badge
     - Opus 4.6 (Anthropic) — Advanced badge
     - Opus 4.7 (Anthropic) — Advanced badge
     - Claude Sonnet 4.6 (Anthropic) — Balanced badge [default selected]
     - Gemini 3 Flash (Google Gemini) — Fastest badge
   - Selected model row has an orange/amber background with a checkmark on the left
   - Non-selected rows have a dark card background
   - Model name is bold white, provider name is lighter gray, in parentheses
   - The whole dropdown has a dark rounded card container with subtle border

4. **Create a ChatInputBar component** at /app/src/components/ChatInputBar.tsx
   - Dark rounded bar at the bottom
   - Left side: selected model name + provider + Balanced badge pill + dropdown chevron
   - Right side: image icon button, database/storage icon button, and an orange circular send button with an upward arrow icon
   - Clicking the model name area toggles the ModelSelectorDropdown above it

5. **Create a ChatWindow component** at /app/src/components/ChatWindow.tsx
   - Dark card with rounded corners
   - Contains a paragraph of placeholder text about summoning a developer
   - Text: "If you need assistance at any stage, you can summon a real developer directly from the Builder. Developers can help with requirements clarification, technical guidance, troubleshooting, implementation challenges, and project-specific questions."
   - Light gray text on dark background

6. **Create the main landing page** at /app/src/pages/LandingPage.tsx
   - Full-viewport dark background (#1a1a1a or similar)
   - Centered layout with max-width container
   - Hero section: large heading like "Build with the best AI models" with a subtitle
   - Below hero: a mock chat UI showing the ChatWindow and ChatInputBar stacked, with the ModelSelectorDropdown overlaid above the ChatInputBar when open
   - The dropdown is shown open by default in the hero to showcase the feature
   - Overall layout is centered both horizontally and vertically

7. **Update /app/src/App.tsx** to render LandingPage
   - Import and render LandingPage as the root component

8. **Ensure /app/src/main.tsx** imports /app/src/styles/global.css once
   - Verify the import exists; add it if missing
