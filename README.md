# AgroAI – Smart Farming Assistant

A multilingual student prototype supporting United Nations SDG 2: Zero Hunger. Built with Botpress Viber, guided playbooks, AI instructions and Knowledge Search.

[Open the published chatbot](https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=3b7ccc19-caf1-4b72-b784-1365480b610b)

## Features
- Crop symptom assessment (not diagnosis)
- Crop selection by location, soil and season
- Irrigation and water conservation
- Soil health and management
- Sustainable farming guidance
- English, Hindi and Marathi responses

## Run and reproduce
Open `index.html` in a browser or use the live link. The HTML is a launcher for the hosted Botpress agent, not a self-hosted model. To recreate the configuration in a new Botpress agent, upload the knowledge file, use the AI instructions and create the five playbooks from `playbooks.md`. Configure a light theme with primary color #2E7D32 and publish. Review and test before deployment.

## Repository contents
- `knowledge/AgroAI_Knowledge_Base.txt`: original uploaded knowledge file
- `ai-instructions.md`: onboarding instructions recorded during setup
- `playbooks.md`: human-readable reconstruction of the observed/requested configuration
- `testing.md`: five observed basic preview tests
- `index.html`: source code for the public chat launcher
- `screenshots/`: screenshots from development, preview and publication

## Limitations
No native Botpress export was located in the Viber interface used. This repository does not include an importable .bpz file, internal runtime source, model weights or a complete machine-readable export. The hosted chatbot depends on Botpress and its availability. The owner reported that the link opened in incognito; independent end-to-end public testing has not been performed. Five basic preview tests are not an accuracy benchmark. The assistant provides general educational guidance, not diagnosis or guaranteed farm advice. Actual SDG impact has not been measured.
