# Database schema reference — prs_db

Complete, generated-from-source column listing for all 23 tables in the
Solcmon / Vyooma backend (`app/backend/app/models/*.py`). For the visual
diagrams (equipment hierarchy, construction log, inspection bridge, weather
monitoring, and the whole-schema map) see `docs/assets/schema-0*.html` /
`.png`, or `docs/assets/index.html` for the downloadable gallery with plain-
English explanations.

**In plain terms:** this is the "every column, every table, nothing left
out" document the diagrams intentionally don't try to be — open this when
you need the exact type or nullability of one specific column; open the
diagrams when you want to understand how the tables relate to each other.

No foreign key in this schema declares `ON DELETE CASCADE` at the database
level — every one defaults to MySQL's `ON DELETE RESTRICT`. SQLAlchemy's
`relationship(cascade="all, delete")` on the ORM side is a Python/session
behaviour only; a raw SQL delete against a parent row is blocked while any
child row still references it.

Legend: **PK** primary key · **FK** foreign key (target noted) · **NN** not
null · **UQ** unique.

---

## Equipment hierarchy

### `plants`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_name | varchar(100) | NN |
| owner | varchar(100) | |
| location | varchar(255) | |
| capacity_mw | float8 | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `blocks`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| drawing_id | integer | FK → drawings.id |
| block_name | varchar(100) | NN |
| provenance | varchar(50) | |
| page_number | integer | |
| page_image_path | varchar(500) | |
| description | varchar(255) | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `inverters`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| block_id | integer | FK → blocks.id, NN |
| inverter_name | varchar(100) | NN |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| rated_power_kw | float8 | |
| provenance | varchar(50) | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `strings`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| inverter_id | integer | FK → inverters.id, NN |
| string_name | varchar(100) | NN |
| voltage | float8 | |
| current | float8 | |
| provenance | varchar(50) | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `panels`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| string_id | integer | FK → strings.id, NN |
| panel_name | varchar(100) | NN |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| rated_power_w | float8 | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |
| status | varchar(20) | |
| prediction | varchar(50) | |
| confidence | float8 | |
| severity | varchar(20) | |
| image_path | varchar(500) | |
| thermal_image_path | varchar(500) | |
| inspected_at | timestamp | |
| provenance | varchar(50) | |
| bbox_x | integer | |
| bbox_y | integer | |
| bbox_width | integer | |
| bbox_height | integer | |

### `combiner_boxes`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| inverter_id | integer | FK → inverters.id, NN |
| combiner_box_name | varchar(100) | NN |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| number_of_inputs | integer | |
| output_current | float8 | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `weather_stations`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| station_name | varchar(100) | NN |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `sensors`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| weather_station_id | integer | FK → weather_stations.id, NN |
| sensor_name | varchar(100) | NN |
| sensor_type | varchar(100) | |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| unit | varchar(50) | |
| latitude | float8 | |
| longitude | float8 | |
| created_at | timestamp | |

### `drawings`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| drawing_name | varchar(200) | NN |
| drawing_type | varchar(100) | NN |
| file_name | varchar(255) | NN |
| file_path | varchar(500) | NN |
| revision | varchar(20) | |
| status | varchar(50) | |
| uploaded_at | timestamp | |

---

## Construction & inspection event logs

### `construction_events`
Append-only (ADR: asset versions with two parents and append-only events) — never UPDATEd; a correction is a new row with `supersedes_event_id` set.

| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| block_id | integer | FK → blocks.id |
| asset_reference | varchar(120) | |
| panel_id | integer | FK → panels.id |
| topology_asset_id | integer | FK → topology_assets.id |
| contractor_id | integer | FK → contractors.id |
| event_type | varchar(20) | NN |
| activity | varchar(40) | NN |
| work_progress | varchar(20) | |
| field_observation | varchar(20) | |
| review_status | varchar(24) | NN |
| remediation | varchar(20) | NN |
| quantity | float8 | |
| quantity_unit | varchar(20) | |
| source | varchar(20) | NN |
| recorded_by_user_id | integer | FK → users.id |
| note | text | |
| image_path | varchar(255) | |
| image_sha256 | varchar(64) | |
| image_bytes | integer | |
| capture_latitude | float8 | |
| capture_longitude | float8 | |
| capture_accuracy_m | float8 | |
| effective_at | timestamp | |
| recorded_at | timestamp | NN |
| supersedes_event_id | integer | FK → construction_events.id (self) |

### `panel_observations`
Operations' mirror of `construction_events` — same append-only shape, enforced at the database level: MySQL/SQLite `BEFORE UPDATE`/`BEFORE DELETE` triggers raise on any attempt to mutate a row (WP-O8).

| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| topology_asset_id | integer | FK → topology_assets.id |
| asset_reference | varchar(120) | |
| layout_panel_id | integer | FK → layout_panels.id |
| round_label | varchar(80) | |
| event_type | varchar(20) | NN |
| source | varchar(20) | NN |
| field_observation | varchar(24) | |
| defect_class | varchar(40) | |
| severity | varchar(12) | |
| urgency | varchar(12) | |
| review_status | varchar(24) | NN |
| remediation | varchar(20) | NN |
| channel | varchar(12) | |
| image_path | varchar(255) | |
| image_sha256 | varchar(64) | |
| image_bytes | integer | |
| model_name | varchar(60) | |
| model_sha256 | varchar(64) | |
| predicted_class | varchar(40) | |
| predicted_score | float8 | |
| runner_up_class | varchar(40) | |
| runner_up_score | float8 | |
| decisive | boolean | |
| in_distribution | boolean | |
| ranked_json | text | |
| recorded_by_user_id | integer | FK → users.id |
| note | text | |
| effective_at | timestamp | |
| recorded_at | timestamp | NN |
| supersedes_observation_id | integer | FK → panel_observations.id (self) |

### `topology_assets`
The resolved, re-match-safe identity `(plant_id, kind, natural_key)` that both event logs above reference — the table that lets Construction and Operations describe the same physical object. Unique on `(plant_id, kind, natural_key)`.

| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| kind | varchar(20) | NN |
| natural_key | varchar(120) | NN |
| centroid_x | float8 | |
| centroid_y | float8 | |
| first_seen_source_sha256 | varchar(64) | NN |
| last_matched_source_sha256 | varchar(64) | NN |
| created_at | timestamp | NN |
| last_matched_at | timestamp | NN |

### `contractors`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| name | varchar(150) | NN |
| scope | varchar(150) | |
| contact | varchar(150) | |
| created_at | timestamp | |

### `activity_baselines`
The approved planned quantity per activity — one row per `(plant_id, activity)`; revising it writes a new row and retires the old one via `superseded_by_id`.

| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| activity | varchar(40) | NN |
| planned_quantity | float8 | NN |
| quantity_unit | varchar(20) | |
| source | varchar(40) | NN |
| source_reference | varchar(200) | |
| recorded_by_user_id | integer | FK → users.id |
| recorded_at | timestamp | NN |
| superseded_by_id | integer | FK → activity_baselines.id (self) |

### `construction_stages`
The six civil/MMS construction stages, measured against the topology extraction. Unique on `(plant_id, code)`.

| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| code | varchar(40) | NN |
| name | varchar(120) | NN |
| sequence | integer | NN |
| description | text | |
| unit | varchar(24) | NN |
| denominator_kind | varchar(24) | NN |
| planned_quantity | float8 | |
| planned_source | varchar(24) | NN |
| blocked_reason | varchar(240) | |
| weight | float8 | |
| weight_source | varchar(24) | NN |
| weight_reference | varchar(200) | |
| activity_codes | varchar(240) | NN |
| created_at | timestamp | NN |
| updated_at | timestamp | NN |

---

## SCADA telemetry

Read-only readings imported from a plant's monitoring system (upload, cloud link or API).

### `scada_sources`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| kind | varchar(10) | NN |
| name | varchar(120) | NN |
| url | text |  |
| header_name | varchar(60) |  |
| secret_encrypted | text |  *(access token, encrypted by the application)* |
| utc_offset_minutes | integer | NN |
| interval_minutes | integer |  |
| last_run_at | timestamp |  |
| last_ok_at | timestamp |  |
| last_added | integer |  |
| last_error | text |  |
| created_at | timestamp | NN |

### `scada_readings`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| plant_id | integer | FK → plants.id, NN |
| source_id | integer | FK → scada_sources.id, NN |
| device | varchar(60) | NN |
| ts | timestamp | NN *(UTC)* |
| ac_power_kw | float8 |  |
| irradiance_wm2 | float8 |  |
| module_temp_c | float8 |  |

Unique together: (plant_id, device, ts).

---

## Auth

### `users`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| username | varchar(50) | NN, UQ |
| email | varchar(255) | UQ |
| full_name | varchar(100) | |
| password_hash | varchar(255) | NN |
| role | varchar(20) | NN |
| is_active | boolean | |
| created_at | timestamp | |

---

## Legacy / standalone (no live FK to the rest of the schema)

### `assets`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| asset_id | varchar(50) | NN, UQ |
| asset_type | varchar(50) | NN |
| asset_name | varchar(150) | NN |
| parent_asset_id | varchar(50) | *(string, not a real FK)* |
| reference_id | integer | NN |
| latitude | float8 | |
| longitude | float8 | |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | |
| installation_date | timestamp | |
| status | varchar(50) | |
| qr_code | varchar(255) | |
| is_active | boolean | |
| created_at | timestamp | |
| updated_at | timestamp | |

### `layouts`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| layout_name | varchar(255) | NN |
| pdf_path | varchar(500) | |
| image_path | varchar(500) | NN |
| width | integer | |
| height | integer | |
| created_at | timestamp | |
| transform_matrix | text | *(added by Alembic, not read by any route yet)* |
| geo_registration_method | varchar(20) | |
| total_panels | integer | |

### `layout_panels`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| layout_id | integer | NN *(plain column, not a declared FK — known ORM/DB divergence)* |
| panel_id | varchar(20) | NN |
| x | integer | NN |
| y | integer | NN |
| width | integer | NN |
| height | integer | NN |
| status | varchar(20) | |
| prediction | varchar(50) | |
| confidence | float8 | |
| severity | varchar(20) | |
| image_path | varchar(500) | |
| thermal_image_path | varchar(500) | |
| inspected_at | timestamp | |
| created_at | timestamp | |

### `report_logs`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| report_type | varchar(20) | NN |
| target_id | integer | NN *(polymorphic, not a declared FK)* |
| target_name | varchar(200) | NN |
| generated_by_username | varchar(50) | NN |
| generated_at | timestamp | |

### `drones`
| Column | Type | Constraints |
|---|---|---|
| id | integer | PK |
| drone_name | varchar(100) | NN |
| manufacturer | varchar(100) | |
| model | varchar(100) | |
| serial_number | varchar(100) | UQ |
| firmware_version | varchar(50) | |
| flight_controller | varchar(100) | |
| battery_capacity | float8 | |
| payload_capacity | float8 | |
| max_flight_time | float8 | |
| max_speed | float8 | |
| latitude | float8 | |
| longitude | float8 | |
| status | varchar(50) | |
| created_at | timestamp | |
