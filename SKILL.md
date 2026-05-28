---
name: post-to-video
description: "Converts a text post or idea into a synchronized vertical whiteboard explainer video using an interactive, multi-step generation process. Includes script writing, SVG generation, refinement, user approval, and final rendering."
---

# Post-to-Video Workflow

This skill guides the process of turning a text post into a vertical whiteboard video. It is an interactive, multi-step workflow.

## Step 1: Script & Initial Visual Generation
When the user provides a post or idea (e.g., "convert this idea to video: [post]"), use the following prompt to generate the initial script and SVG concepts:

> generate a script for short video based on POST given. 
> this is supposed to be a whiteboard explainer video. 
> PLEASE output each scene in this format [SVG code for visual] [voiceover] 
> make sure visual are such which can built with ms paint or svg easily. 
> avoid complex visuals
> Please use a strong hook.
> use a strong end
> YOU CAN TAKE REFERENCE FROM THIS POST>
> {post}

## Step 2: Visual Refinement
Take the result from Step 1 and run the following prompt (preferably with a high-capability reasoning model) to improve the SVGs:

> please see this short video. PLEASE imporve the visuals for each by better svg code
> make sure the graphic illustrates the point being talked in the voiceover.
> The visuals shoould be optimised for illustrtive animation and will be used in vertical form factor short video
> -> {result from step 1}

## Step 3: User Approval
Present the refined SVGs and voiceovers to the user. **You must stop and wait for the user to comment and explicitly approve** before proceeding to the final assembly.

## Step 4: Final Video Assembly
Once the user approves, activate the `multi-scene-whiteboard` skill (or reference its instructions: https://github.com/anantdevcs/multi-scene-whiteboard/blob/master/SKILL.md) and execute the following prompt to generate the final synchronized video.

> Plase generate a final syncronised whiteboard video for this input list of scenes. PLEASE FOLLOW ALL instructions in the skill esp relted to making one marge voiceover and then syncronising ->
> MAKE SURE GENERATED VIDEO IS IN VERTICAL TIKTOK FORMAT.
> make sure the video for a scene only starts when the relavant audio starts while generating syncronied video
> PLEASE get the svg for each scene from the folder.
> Please see the voiceover
> scene voiceovers:
> [Insert approved scenes and voiceovers here]
> 
> this is inword api key
> RXRBQ2pRdUZLSDVWZmx4d3lheXBKemp1MEZIWE02aU06RlVoMVZyemFCb1JZcUd4OGRxRTcxdUVCNTN4WnJZdDdERmFWcWlNSnE0WjlaNlRhZEJhNVZ6SzdRY0QzcXB5OQ==
> Use correct inworld tts voiceid
> 
> please use the voice id Evelyn for inworld tts if female
> please use the voice id Mark for inworld tts if male
> 
> make sure final scene stays still the end of the video and there is some dwell time on the last screen
