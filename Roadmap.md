## Features & QOL

**BACKEND**
- [ ] 🎨 enhance logging
- [ ] 🎨 Utils structure refacto: `utils/security.py`, ...
- [ ] 🚀 OIDC Authentication support
- [ ] ✨ API Token to full usage API, retrieve user based on Token
- [ ] 🚀 PRAGMA SQLITE Foreign Key - Delete cascade
- [ ] ✨ Registration enable/disable

**FRONTEND**
- [ ] 🐛 iOS PrimeNG Popover fix
- [ ] 🐛 (dashboard) Defer placeholder, fix on mobile no skeleton
- [ ] :sparkles: Make a documentation or guided-tour


### Admin Panel
- [ ] :rocket: Create an Admin Panel to manage users
- [ ] :sparkles: Restore data feature


### Statistics
- [ ] :zap: Option to use Whoop API directly
- [ ] :zap: Whoop Export: "magic" checkbox, trying to correct the Whoop date errors (eg: 27 27 29 -> 27 **28 magic** 29)
- [ ] :sparkles: Apple Watch data parsing
- [ ] ✨ Hardcoded `INFO` Category in graph, to display Strain/Recovery/Info if the day had an info (sick, vacation, etc.)


### Assistant
**BACKEND**
- [ ] :rocket: 2FA Authentication support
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
- [ ] 🚀 (Settings) Inputs for OpenAI API Base URL (defaults to OpenAI API), API Key
- [ ] 🚀 (Assistant) Component


## Chore & Github
- [ ] :construction_worker: Use Github CI to build releases

**FRONTEND**
- [ ] :zap: Zoneless Angular refacto
- [ ] :zap: Use Angular signals