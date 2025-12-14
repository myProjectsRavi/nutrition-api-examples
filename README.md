# Nutrition Tracker API - SDK Examples

[![RapidAPI](https://img.shields.io/badge/RapidAPI-Nutrition%20Tracker-blue)](https://rapidapi.com/anonymous617461746174/api/nutrition-tracker-api)
[![Documentation](https://img.shields.io/badge/docs-website-green)](https://myprojectsravi.github.io/nutrition-api-web/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Official SDKs and examples for the **Nutrition Tracker API** - Get 25+ nutrients from natural language food queries.

## 🚀 Quick Links

| SDK | Repository | Language |
|-----|------------|----------|
| **Python SDK** | [nutrition-api-python](https://github.com/myProjectsRavi/nutrition-api-python) | Python 3.7+ |
| **JavaScript SDK** | [nutrition-api-js](https://github.com/myProjectsRavi/nutrition-api-js) | Node.js 14+ |
| **Java SDK** | [nutrition-api-java](https://github.com/myProjectsRavi/nutrition-api-java) | Java 11+ |

## 📖 Getting Started

### 1. Get Your Free API Key

Sign up at [RapidAPI](https://rapidapi.com/anonymous617461746174/api/nutrition-tracker-api) to get your API key.

### 2. Choose Your Language

#### Python
```bash
git clone https://github.com/myProjectsRavi/nutrition-api-python.git
cd nutrition-api-python
pip install requests
```

```python
from nutrition_api import NutritionAPI

api = NutritionAPI(api_key="YOUR_RAPIDAPI_KEY")
result = api.calculate("100g grilled chicken breast")
print(f"Protein: {result['Protein']['value']}g")
```

#### JavaScript / Node.js
```bash
git clone https://github.com/myProjectsRavi/nutrition-api-js.git
cd nutrition-api-js
npm install
```

```javascript
const NutritionAPI = require('./nutritionApi');

const api = new NutritionAPI('YOUR_RAPIDAPI_KEY');
const result = await api.calculate('100g grilled chicken breast');
console.log(`Protein: ${result.Protein.value}g`);
```

#### Java
```bash
git clone https://github.com/myProjectsRavi/nutrition-api-java.git
cd nutrition-api-java
javac -d out src/com/nutritionapi/*.java
java -cp out com.nutritionapi.Example
```

```java
NutritionAPI api = new NutritionAPI("YOUR_RAPIDAPI_KEY");
Map<String, Object> result = api.calculate("100g grilled chicken breast");
Map<String, Object> protein = (Map<String, Object>) result.get("Protein");
System.out.println("Protein: " + protein.get("value") + "g");
```

## ✨ Features

All SDKs provide:

- ✅ **25+ nutrients** in every response (including free tier)
- ✅ **Natural language input** - "100g chicken breast and 1 cup rice"
- ✅ **Multi-item meals** - aggregate nutrition for entire meals
- ✅ **Hierarchical fat breakdown** - saturated, mono, poly, trans, other
- ✅ **USDA data source** - laboratory-analyzed, peer-reviewed
- ✅ **<100ms response time** - edge-cached for speed
- ✅ **Error handling** - properly typed exceptions

## 📊 API Response Example

```json
{
    "Energy": { "value": 156, "unit": "kcal" },
    "Protein": { "value": 31.02, "unit": "g" },
    "Fat": {
        "value": 3.57,
        "unit": "g",
        "breakdown": {
            "saturated": { "value": 1.01, "unit": "g" },
            "monounsaturated": { "value": 1.24, "unit": "g" },
            "polyunsaturated": { "value": 0.77, "unit": "g" },
            "other": { "value": 0.55, "unit": "g" }
        }
    },
    "Vitamin B-6": { "value": 0.6, "unit": "mg" },
    "Vitamin B-12": { "value": 0.34, "unit": "µg" },
    "Iron, Fe": { "value": 1.04, "unit": "mg" },
    "Calcium, Ca": { "value": 15, "unit": "mg" }
}
```

## 💰 Pricing

| Tier | Price | API Calls/Month | Items/Request |
|------|-------|-----------------|---------------|
| **Free** | $0 | 1,000 | 2 |
| **Starter** | $30 | 50,000 | 5 |
| **Business** | $50 | 100,000 | 10 |

**All tiers include the same 25+ nutrients!**

## 🔗 Links

- 📖 [Full Documentation](https://myprojectsravi.github.io/nutrition-api-web/)
- 🚀 [Get API Key](https://rapidapi.com/anonymous617461746174/api/nutrition-tracker-api)
- 🐛 [Report Issues](https://github.com/myProjectsRavi/nutrition-api-examples/issues)

## 📁 Repository Structure

```
nutrition-api-examples/
├── README.md           # This file
├── LICENSE             # MIT License
└── links/
    ├── python.md       # Links to Python SDK
    ├── javascript.md   # Links to JavaScript SDK
    └── java.md         # Links to Java SDK
```

## License

MIT License - see [LICENSE](LICENSE) for details.

---

**Built with ❤️ for developers who want accurate nutrition data without the hassle.**
