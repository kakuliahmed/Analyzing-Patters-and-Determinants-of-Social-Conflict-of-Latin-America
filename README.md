# SCAD Latin America Analysis Project

## Overview

This project is a comprehensive data analysis and machine learning study of the Social Conflict Analysis Database (SCAD) for Latin America, spanning the period 1989-2017. The analysis encompasses data cleaning, exploratory data analysis, time series forecasting, geospatial mapping, and topic modeling to understand patterns, trends, and predictability of social and political conflict events in the region.

## Dataset

Source: SCAD 2018 Latin America Final Dataset
Format: CSV (encoded in ISO-8859-1)
Time Period: 1989-2017
Geographic Scope: Latin American countries
Primary Record: Unique event identifiers (eventid)

The dataset contains information on social conflict events including demonstrations, riots, strikes, violence, and government repression actions.

## Project Structure

### 1. SCAD data cleaning.ipynb

Objective: Initial data preprocessing and preparation for downstream analysis

Key Operations:
- Load dataset and perform missing value assessment
- Remove unnecessary columns (gislocnum, id, ccode, elocal, startdate, enddate, coder)
- Standardize text fields through whitespace stripping and title casing
- Reconcile event type and escalation classification
- Reclassify missing issue codes as zero values
- Convert date components (year, month, day) to proper datetime format
- Classify events into violence categories (Violent/Non-Violent) based on event type and escalation patterns
- Categorize events by type group (Demonstration, Riot, Strike, etc.)
- Export cleaned dataset as Excel file for downstream use

Output: cleaned_data_LA.xlsx

### 2. SCAD EDA.ipynb

Objective: Comprehensive exploratory data analysis of event characteristics

Key Analyses:
- Descriptive statistics across all variables
- Event distribution by country and geographic location
- Analysis of event types (etype) and escalation patterns
- Identification of primary and secondary actors and targets
- Government targeting analysis (central and regional)
- Examination of participant counts and death tolls
- Government repression type classification and distribution
- Location precision and geographic comment analysis
- Gender-focused and LGBTQ-related event identification
- Violence classification and event type group distribution
- Mapping of event codes to human-readable descriptions
- Statistical summaries and visualization of key dimensions

Visualizations: Bar charts, histograms, distribution plots for categorical and continuous variables

### 3. SCAD Deaths TS.ipynb

Objective: Time series analysis and forecasting of conflict-related deaths

Methodology:
- Monthly aggregation of death counts with code normalization (-99: unknown, -88: small, -77: large)
- Time series decomposition to identify trend, seasonal, and residual components
- Stationarity testing using Augmented Dickey-Fuller (ADF) test
- Autocorrelation and partial autocorrelation analysis (ACF/PACF)
- Rolling statistics calculation (mean and standard deviation)

Forecasting Models Implemented:
1. SARIMA (Seasonal ARIMA): order=(1,1,1), seasonal_order=(1,0,1,12)
2. Holt-Winters Exponential Smoothing with additive trend and seasonality
3. Facebook Prophet with yearly seasonality
4. XGBoost Regressor with 12-month lag features
5. Random Forest Regressor with lag features
6. Random Forest with rolling average features
7. Multi-Layer Perceptron (MLP) with feature scaling
8. LSTM (Long Short-Term Memory) neural network with scaled inputs

Train-Test Split: 2016-12-31 boundary (training through 2016, testing 2017)

Evaluation Metrics: Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE)

Feature Engineering: Lag features (1, 2, 3, 6, 12 months), rolling means, and rolling standard deviations

Future Forecasting: 2018-2019 projections using trained MLP model

### 4. SCAD Events TS.ipynb

Objective: Time series analysis and forecasting of monthly event counts

Key Components:
- Duplicate event removal and monthly aggregation
- Time series decomposition (additive model)
- Stationarity assessment and ACF/PACF analysis
- Rolling statistics visualization

Forecasting Methods:
1. Auto ARIMA (automatic parameter selection using pmdarima)
2. SARIMA with manual parameter tuning
3. Holt-Winters Exponential Smoothing
4. Facebook Prophet
5. XGBoost with lag features
6. Random Forest with and without rolling features
7. Multi-Layer Perceptron neural network
8. LSTM network for sequence prediction

Train-Test Split: 2017-01-01 boundary

Validation Checks: Data leakage assessment, scaling verification, and train-test separation confirmation

Future Forecasting: 2018-2019 event count projections

### 5. SCAD Grouping Maps.ipynb

Objective: Geographic visualization and spatial analysis of conflict events

Mapping Capabilities:
- Three temporal period analysis (Before 2000, 2001-2010, 2011-2017)
- Event type classification using marker styles:
  - Circle: Demonstrations
  - Triangle: Riots
  - Square: Strikes
  - X-marker: Violence not targeting government
  - Diamond: Violence targeting government
- Country-based color coding (12-country differentiation)
- Basemap integration using CartoDB Positron tiles

Interactive Maps (Folium-based):
1. Violence Hotspot Map: Heatmap visualization of violent vs non-violent events
2. Event Type and Violence Map: Combined event type markers with violence classification
3. Complex Etype-Issue Map: Event type markers with issue-category heatmaps
   - Issue categories include economics, elections, environment, human rights, ethnic/religious issues, violence, and others
   - Layer control for toggling different event types and issues

Cartographic Features:
- Country border overlays with GeoJSON
- MarkerCluster for scalable point visualization
- Tooltips and popup information
- Customizable color gradients and transparency

### 6. SCAD Topic Modeling.ipynb

Objective: Latent Dirichlet Allocation (LDA) topic discovery from event notes

Methodology:
- Text preprocessing: lowercasing, removing special characters, tokenization
- Lemmatization and stopword removal using NLTK
- CountVectorizer with parameters (max_df=0.95, min_df=2)
- LDA with 4-topic configuration

Analysis Components:
1. Top words per topic extraction and visualization
2. Topic probability assignment to each document
3. Dominant topic classification for each event
4. Regional topic distribution analysis by country
5. Event type-specific topic distribution patterns
6. Yearly topic trends with peak detection using scipy.signal.find_peaks
7. Historical event annotation (1994 Chiapas, 2004/2010 Haiti events, Venezuela/Mexico crises)
8. Comprehensive topic profiling including:
   - Geographic concentration
   - Event duration and escalation rates
   - Actor and target distributions
   - Government targeting patterns
   - Participant and casualty characteristics
   - Repression severity
   - Gender and LGBTQ focus
   - Primary issues

Topic Profile Output: Detailed summary table exported to Topic_Profiles.xlsx

### 7. SCAD Visualization and EDA.ipynb

Objective: Advanced analytical visualizations and escalation pattern analysis

Content:
- Violence type distribution trends over time (stacked bar chart)
- Escalation frequency analysis (pie chart showing escalated vs non-escalated events)
- Escalation rates by event type (bar chart visualization)
- Escalation destination analysis (types of events that escalations target)
- Duration normalization (Min-Max and Z-score standardization)
- Statistical comparison of event duration by escalation status (Mann-Whitney U test)
- Issue-based escalation analysis: heatmap showing escalation rates by issue category and event type
- Event type classification with detailed code mappings (10 etype categories)

Statistical Testing:
- Mann-Whitney U non-parametric test for duration differences
- Correlation and statistical significance assessment

## Technical Stack

Programming Language: Python 3.x

Core Libraries:
- Data Processing: pandas, numpy
- Visualization: matplotlib, seaborn, folium, geopandas, contextily
- Time Series Analysis: statsmodels (ARIMA, SARIMA, Holt-Winters, decomposition)
- Forecasting: Prophet (Facebook), pmdarima (auto-ARIMA)
- Machine Learning: scikit-learn (RandomForest, XGBoost, preprocessing, metrics)
- Deep Learning: TensorFlow/Keras (MLP, LSTM)
- NLP: nltk (stopwords, lemmatization), scikit-learn (CountVectorizer, LDA)
- Statistical Analysis: scipy
- Geospatial: GeoPandas, Folium, Contextily

## Key Findings and Insights

### Data Characteristics
- Dataset contains comprehensive coverage of social conflict events across multiple Latin American countries
- Events span demonstrations, strikes, riots, and various forms of violence
- Death tolls and participant counts show right-skewed distributions with significant variability

### Escalation Patterns
- Events demonstrate clear escalation tendencies based on type and context
- Duration of events shows correlation with escalation likelihood
- Specific issues (particularly domestic violence and political/economic issues) drive higher escalation rates

### Temporal Trends
- Monthly event and death counts exhibit seasonal patterns with yearly cycles
- Time series analysis reveals non-stationary characteristics in raw data
- Multiple peaks correspond to significant historical events (Haiti crises, Venezuela protests, Mexico drug war)

### Forecasting Performance
- Multiple models tested across both event count and death count predictions
- Machine learning approaches (Random Forest, XGBoost) and neural networks (LSTM, MLP) demonstrate competitive performance
- Lag-based features and rolling statistics improve forecast accuracy
- Different models show varying strengths for short-term vs long-term forecasting

### Geographic Distribution
- Events concentrate in specific regions with notable hotspots identifiable through spatial analysis
- Mapping reveals country-specific patterns and temporal evolution of conflict geography

### Topic Analysis
- LDA reveals distinct thematic clusters within conflict discourse
- Topics correlate with specific geographic regions, event types, and temporal periods
- Historical events create identifiable peaks in topic distributions

## Data Output Files

- cleaned_data_LA.xlsx: Processed dataset for analysis
- Topic_Profiles.xlsx: Detailed topic characterization
- HTML Map Files: Interactive geographic visualizations
  - violence_hotspot_map.html
  - combined_etype_violence_map.html
  - etype_issue_combined_hotspot_map.html

## Usage and Reproducibility

To execute the analysis pipeline:

1. Ensure the source dataset (SCAD2018LatinAmerica_Final.csv) is located in the specified directory
2. Run notebooks sequentially:
   - Start with SCAD data cleaning.ipynb
   - Proceed to EDA and visualization notebooks
   - Execute time series notebooks for forecasting analysis
   - Run mapping and topic modeling notebooks as needed

Dependencies must be installed prior to execution. File paths in notebook cells require adjustment to local environment.

## Limitations and Considerations

- Time series models trained on historical data (1989-2016) with 2017 validation; future forecasts require careful interpretation
- Topic modeling quality depends on data quality of text fields (issuenote)
- Geographic analyses depend on coordinate precision and availability
- Forecast accuracy varies by model and forecast horizon
- Analysis focused on recorded events; unreported incidents not captured in dataset

## Notes for Future Work

- Integration of additional data sources for validation
- Advanced neural architecture exploration (attention mechanisms, transformer models)
- Ensemble forecasting methods combining multiple models
- Dynamic topic modeling accounting for temporal evolution
- Causal inference analysis on event triggers
- Social network analysis of actor interactions
- Real-time monitoring system development

---

Project Status: Complete analytical framework
Last Updated: 2025
Data Period Covered: 1989-2017
