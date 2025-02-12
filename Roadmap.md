## 1.X - QOL & Features

**BACKEND**
- 🚀 (Bloc) Programming part
- 🎨 enhance logging
- 🎨 Utils structure refacto: `utils/security.py`, ...
- 🚀 PRAGMA SQLITE Foreign Key - Category Delete cascade 
- 🚀 `@field_validator` to handle empty value, like `"next_in": ""`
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
- 🚀 (bloc) In Bloc Modal, handle the `programming`
- ✨ (template) New component templates to interact with templates
- 🚀 (template) `templates` in User Menu
- 🚀 (template) `Add to template` in Bloc's actions menu
- 🚀 (template) Create Bloc from Template
- 🐛 iOS PrimeNG Popover fix
- 🐛 (dashboard) Defer placeholder, fix on mobile no skeleton
- ✨ (dashboard) Create a Bloc Handle icon to drag n Drop blocs using the handle
- ✨ (settings) Order Categories feature
	- Display categories as list, with drag n drop and arrows,
	- "Save" button, put categories with new weight according to sort


## 2.X - Statistics

**BACKEND**
- 🚀 (Statistics) Generic stats
	- `get_blocCountByCategory`
	- `get_blocWeekStat` (reduce:sum category.blocs.duration)
- ✨ (Statistics) Whoop archive export data parsing

**FRONTEND**
- 🚀 (Statistics) Generic graphs
	- Blocs count by Category
	- Weekly workouts duration (sum(bloc.duration))
- ✨ (Statistics) Whoop Data graphs
	- HR
	- HRV
	- Strain/Recovery
- ✨ (Statistics) Whoop archive upload


## 3.X - Assistant / API

**BACKEND**
- ✨ API Token to full usage API, retrieve user based on token
- 🚀 LLM Server: Default to OpenAI, can be customized to point to selfhosted ollama instance
```python
client = OpenAI(
    base_url='', <- OpenAI API base url or selfhosted instance
    api_key='',
)
```
- ✨ LLM Context personas
	- Scientific expert,
	- Workout programming coach
- ✨ LLM Chat custom `response_format`


**FRONTEND**
- 🚀 (Settings) Inputs for OpenAI API Base URL (defaults to OpenAI API), API Key
- 🚀 (Assistant) Component
