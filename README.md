# Delta_FOTA
This project implements a secure OTA firmware update system for STM32F407 using ESP32 WiFi. It ensures integrity with SHA-256, encrypted HTTPS/TLS communication, and dual-bank flash for fail-safe updates with automatic rollback. Delta patching reduces bandwidth, and AWS (S3, Lambda, API Gateway) enables secure firmware distribution.
