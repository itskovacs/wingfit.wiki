## QOL & Features

**BACKEND**
- [ ] 🎨 enhance logging
- [ ] 🎨 Utils structure refacto: `utils/security.py`, ...
- [ ] ✨ API Token to full usage API, retrieve user based on Token
- [ ] 🚀 PRAGMA SQLITE Foreign Key - Category Delete cascade 
- [ ] 🚀 `@field_validator` to handle empty value, like `"next_in": ""`
```python
class ...(SQLModel):
    ....

@field_validator("key1", "key2", mode="before")
@classmethod def handle_empty(cls, v):
    if v in ("", None): # Convert empty string or None to default
        return 0 if info.field_name == "repeat" else 1
    return v
```

**FRONTEND**
- [ ] 🐛 iOS PrimeNG Popover fix
- [ ] 🐛 (dashboard) Defer placeholder, fix on mobile no skeleton
- [ ] ✨ (dashboard) Create a Bloc Handle icon to drag n Drop blocs using the handle
- [ ] ✨ (settings) Order Categories feature
	- Display categories as list, with drag n drop and arrows,
	- "Save" button, put categories with new weight according to sort


## Statistics

**BACKEND**
- [ ] 🚀 (Statistics) Generic stats
	- `get_blocCountByCategory`
	- `get_blocWeekStat` (reduce:sum category.blocs.duration)
- [ ] ✨ (Statistics) Whoop archive export data parsing

**FRONTEND**
- [ ] 🚀 (Statistics) Generic graphs
	- Blocs count by Category
	- Weekly workouts duration (sum(bloc.duration))
- [ ] ✨ (Statistics) Whoop Data graphs Strain/Recovery
- [ ] ✨ (Statistics) Whoop archive upload


## Assistant

**BACKEND**
- [ ] 🚀 LLM Server: Default to OpenAI, can be customized to point to selfhosted ollama instance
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
