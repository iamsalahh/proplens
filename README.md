# Proplens

Proplens is a real estate investment analysis tool built using Kotlin Multiplatform (KMP). It helps investors evaluate property deals by calculating key financial metrics and comparing them against market benchmarks.

## Core Features

- **Deal Analysis**: Automatically calculates Price per Sqft, Gross Yield, Net Yield, and Monthly Cashflow.
- **Multiple Input Methods**:
  - **Screenshot Analysis**: Upload screenshots of property listings for quick extraction.
  - **Paste Listing**: Paste URLs or text descriptions to analyze deals.
  - **Manual Entry**: Detailed step-by-step entry for precise control over property data.
- **Market Comparison**: Compares property metrics against area-specific averages (e.g., Dubai Marina, Downtown Dubai, JVC, Palm Jumeirah).
- **Investment Verdicts**: Provides a quick verdict (Underpriced, Fair, or Overpriced) based on market data.
- **Deal History**: Keep track of analyzed and saved deals.
- **Customizable Assumptions**: Users can define their own LTV (Loan-to-Value) and Interest Rate percentages to refine cashflow estimates.

## Project Structure

The project follows a modular architecture using Kotlin Multiplatform:

- **`shared/`**: Contains the core business logic, domain models, and data repositories.
  - `domain/`: Use cases like `AnalyzeDealUseCase` and domain models.
  - `data/`: In-memory repository implementations for deals, market stats, and user assumptions.
- **`androidApp/`**: A native Android application built with Jetpack Compose.
  - Features modern navigation, Material 3 UI, and a comprehensive set of screens for property evaluation.

## Tech Stack

- **Kotlin Multiplatform (KMP)**
- **Jetpack Compose** (Android UI)
- **Kotlin Coroutines**
- **Material 3**
- **Jetpack Navigation**
