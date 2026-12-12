# Member 5 — Environmental & Weight Analysis

## Folder Structure
- `twin_backend/analysis/environment/temperature_analysis.py`
- `twin_backend/analysis/environment/humidity_analysis.py`
- `twin_backend/analysis/environment/weight_analysis.py`
- `twin_backend/analysis/environment/environment_analysis.py`
- `mock_data.py`
- `tests/test_analysis.py`

## Functions & Inputs
- `analyze_temperature(telemetry_history, thresholds=None)`
- `analyze_humidity(telemetry_history, thresholds=None)`
- `analyze_weight(weight_history, thresholds=None)`
- `analyze_environment(telemetry_history, temp_thresholds=None, humidity_thresholds=None)`

Input parameter is a list of telemetry dictionaries containing `temperatureC`, `humidityPct`, `weightKg`, `deviceId`, and `timestampUtc`.

## Default Thresholds
- Temperature: `high_temp_c = 36.0`, `low_temp_c = 18.0`, `change_threshold_c = 1.5`
- Humidity: `high_humidity_pct = 75.0`, `low_humidity_pct = 35.0`, `change_threshold_pct = 5.0`
- Weight: `gradual_gain_min_kg = 0.5`, `sudden_drop_min_kg = 1.0` (minimum 2 readings required to detect trend or sudden loss)

## Run & Test
- Run sample outputs: `python mock_data.py`
- Run unit tests: `python -m pytest -v`