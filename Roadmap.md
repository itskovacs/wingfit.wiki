## Features & QOL

**BACKEND**
- [ ] :zap: Use Alembic for db migrations
- [ ] :zap: Better OIDC Authentication support
- [ ] :sparkles:  API Token to full usage API, retrieve user based on Token (prio. to get blocs)
- [ ] :sparkles: MFA QRCode image generation

**FRONTEND**
- [ ] :sparkles: Make a documentation or guided-tour
- [ ] :sparkles: Public SharedWeek feature
- [ ] :art: Use camelCase style-guide


### Admin Panel
- [ ] :sparkles: Manage config


### Statistics
- [ ] :zap: Option to use Whoop API directly
- [ ] :sparkles: Support for Apple Watch parsing (via Apple Health app export)
- [ ] :sparkles: Support for other smartwatch (Google Pixel, Samsung Watch, Garmin)
- [ ] :top: Calculate Strain/Recovery based on other metrics for Apple Watch and others
- [ ] :sparkles: Create a shortcut on iPhone to directly share from the Phone to Wingfit the Health export to parse
- [ ] :lipstick: Allow users to choose their preferred HRV method (e.g. SDNN, RMSSD) when available
- [x] :sparkles: Month milestones instead of 30 days rolling days
- [ ] :lipstick: Fix overflow-x on mobile
- [ ] :zap: Handle smartwatch Brand changing
- [ ] :sparkles: Candlestick-like graph for weekday duration

### Assistant
**BACKEND**
- [ ] 🚀 LLM Server: Defaults to OpenAI, can be customized to point to selfhosted ollama instance
```python
client = OpenAI(
    base_url='', <- OpenAI API base url or selfhosted instance
    api_key='',
)
```
- [ ] ✨ LLM Context personas
	- Scientific expert,
	- Workout programming coach
- [ ] ✨ LLM Chat custom `response_format`


**FRONTEND**
- [ ] 🚀 (Admin Panel) Inputs for OpenAI API Config
- [ ] 🚀 (Assistant) Component


## Chore & Github
- [ ] :construction_worker: Use Github CI to build releases

**FRONTEND**
- [ ] :zap: Zoneless Angular refacto
- [ ] :zap: Use Angular signals

**BACKEND**
- [ ] :zap: Define Exceptions constants (`Define a constant instead of duplicating this literal "Invalid Token" 3 times.`, using `constant.py`)