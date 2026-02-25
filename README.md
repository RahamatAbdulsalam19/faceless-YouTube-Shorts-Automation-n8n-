# Faceless YouTube Automation (n8n)

Built a fully autonomous content studio that generates high-quality social media videos from scratch. This system takes a simple topic from a spreadsheet and handles the heavy lifting: writing scripts, generating custom AI visuals, and editing them into a finished video. It’s designed to run a "faceless" YouTube or TikTok channel on autopilot, allowing for consistent daily posting without manual effort.

## Key Accomplishments
The "Virtual Scriptwriter": Set up specialized AI agents to write engaging hooks, intros, and outros that keep viewers watching.

Custom Visual Production: Connected the workflow to high-end image and video generators (like Runway) to create unique footage for every single clip.

Smart "Wait & Watch" System: Built-in logic that knows exactly when a video is finished rendering before moving to the next step—no more broken files or half-finished exports.

Centralized Command Center: Everything is controlled from a single Google Sheet; if you can type a sentence in a cell, you can produce a professional video.

# The Big Challenges I Tackled
Making AI Sound Human: I spent time refining the "Agent" prompts so the scripts don't sound like a robot, focusing on high-retention storytelling for shorts.

Handling Slow Renders: AI video takes time to "cook." I designed a polling system that checks the status of the video every minute, ensuring the workflow only proceeds once the file is 100% ready.

Clean Formatting: I added "cleaning" steps to strip out weird AI code or extra line breaks, so the final captions and titles look perfect on screen.

# Technical Summary: The Workflow Journey
I broke this project down into four distinct "departments" that talk to each other:

The Brainstorm: It starts by grabbing an idea from a Google Sheet. My custom GPT-4o agents then "brainstorm" the script, ranking the best angles to ensure the content is actually interesting.

The Art Studio: The script is handed off to an Image Agent. This part of the flow creates specific prompts for PiAPI, generating a set of high-quality images that match the story.

The Film Lab: To move beyond static images, I integrated Runway. The workflow triggers a video generation, waits for the cloud to finish the render, and then "checks" to make sure the file is ready for download.

The Final Edit: All the pieces—scripts, images, and video clips—are merged and sent to a Render API. The finished video link is then saved back to the spreadsheet, ready to be posted.

# Tools Used
Workflow: n8n

Intelligence: OpenAI (GPT-4o)

Visuals: Runway & PiAPI

Database: Google Sheets

Video Engine: Creatomate / JSON2Video
