# Eatwise

A Java Spring Boot backend (`com.eatwise`) for scanning and comparing food product ingredient and nutrition labels.

## Features

- **Label Scanning (`scanLabel`)**: Accepts a label image (`MultipartFile`) and a user dietary/health goal, extracts text using `AiVisionService`, parses ingredients and nutrition data with `IngredientParser`, and generates a `ScanResult` containing a health score, detected `RedFlag` items, goal-specific feedback, and a recommendation.
- **Label Comparison (`compareLabels`)**: Accepts two label images (`MultipartFile`, `MultipartFile`) and returns a `CompareResult` comparing both `ProductSummary` objects along with a winner and reasoning.
- **Health Check (`healthCheck`)**: Provides a health-check endpoint returning status metadata.
- **CORS Support (`CorsConfig`)**: Configures a Spring `CorsFilter` for cross-origin API access.

## Repository Structure

```text
eatwise/
├── EatWiseApplication.class        # Spring Boot entry point (com.eatwise.EatWiseApplication)
├── controller/
│   └── EatWiseController.class     # REST controller (healthCheck, scanLabel, compareLabels)
├── service/
│   └── EatWiseService.class        # Core orchestration for label scanning & comparison
├── ocr/
│   └── AiVisionService.class       # Extracts text from uploaded label images
├── analysis/
│   ├── IngredientParser.class      # Parses ingredients list and nutrition map
│   └── HealthAnalyzer.class        # Detects red flags, computes health score & feedback
├── model/
│   ├── ScanResult.class            # Scan response model
│   ├── CompareResult.class         # Comparison response model
│   ├── ProductSummary.class        # Product name, health score, and nutrition summary
│   └── RedFlag.class               # Ingredient/nutrition red flag (name, reason, severity)
└── config/
    └── CorsConfig.class            # CORS filter configuration
```

> **Note:** This repository currently contains compiled `.class` files rather than `.java` source files or a build configuration (`pom.xml` / `build.gradle`).
