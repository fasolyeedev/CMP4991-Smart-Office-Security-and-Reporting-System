# Smart Office Security and Reporting System

A prototype for monitoring two office camera feeds during configured hours. When the system detects a person, it sends an email alert with one image from the camera that detected them. The project will measure how lighting affects detection and whether the system can meet its speed and alert latency targets.

## Project status

The system is in the planning stage. **Rust** is the primary language for the video-processing application. The application will use the Rust `opencv` crate to capture or receive and preprocess frames. **Raspberry Pi and ESP32-based hardware** are under consideration for the embedded setup. If an ESP32 is used to stream video, its firmware can be developed separately from the Rust application.

## Planned workflow

1. Capture or receive both camera feeds during the configured monitoring hours.
2. Preprocess frames with OpenCV and run a single lightweight person-detection model across both feeds.
3. Send a captured image by email when a person is detected.
4. Process video locally and avoid continuous recording during normal operation. Delete office footage collected for evaluation once testing is complete.

The team will test desktop processing and evaluate whether the embedded device can run detection locally or should stream video to the desktop.

## Evaluation targets

| Metric | Target |
| --- | --- |
| Training dataset | At least 20,000 images covering different lighting conditions |
| Person detection | AP@0.50 above 80% on both the validation and held-out test sets |
| Video throughput | More than 20 processed frames per second per camera, with both feeds active |
| Email alert latency | Under 2 seconds from the person's first appearance in the video to acceptance by the outgoing mail server |

AP@0.50 is average precision measured at an intersection-over-union threshold of 0.50. Detection results will also be reported by lighting condition to show how performance changes in dim scenes.

## Project structure

| Path | Purpose |
| --- | --- |
| `Cargo.toml` | Rust package manifest |
| `src/main.rs` | Application entry point |
| `src/camera.rs` | Camera inputs and OpenCV frame preprocessing |
| `src/detection.rs` | Model loading and person detection |
| `src/monitoring.rs` | Monitoring schedule and coordination of both feeds |
| `src/alerts.rs` | Email alerts with a captured image |
| `.gitignore` | Excludes build output, local secrets, datasets, model weights, and recordings |

With Rust and Cargo installed, run `cargo run` from the repository root. The starter application prints its name. Camera processing, model inference, and email alerts are planned.

## Roadmap

- Prepare the dataset and create separate training, validation, and test sets.
- Fine-tune and validate a lightweight person detector.
- Integrate both camera feeds, the monitoring schedule, and email alerts.
- Test the desktop and embedded configurations and document the results.
