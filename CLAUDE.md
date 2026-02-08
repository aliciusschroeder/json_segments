# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a C library for segmenting and reassembling large JSON objects, designed for resource-constrained environments and IoT communication protocols (like ESP-NOW with 250-byte limits). The library splits JSON objects into smaller segments for transmission and reassembles them upon receipt.

## Key Dependencies

- **cJSON**: External JSON parsing library (https://github.com/DaveGamble/cJSON) - must be installed/linked separately

## Architecture

### Core Data Flow

1. **Segmentation (Sending)**: `json_segments_split_string()` → creates array of cJSON segment objects
2. **Reception (Receiving)**: `json_segments_parse_input()` → `json_segments_add()` → `json_segments_merge()` → user callback
3. **Cleanup**: `json_segments_check_timeout()` or `json_segments_delete_segments()`

### JSON Segment Format

Each segment is a cJSON object with fields:
- `uid` (string): Unique identifier for the complete JSON object
- `seq` (number): Sequence number (1-indexed)
- `abs` (number): Total number of segments
- `seg` (string): String fragment of the original JSON

### Global State Management

The library maintains global state in `all_json_segments` (array of `JsonSegmentInfo` structs), tracking partial JSON objects currently being reassembled. Each entry contains:
- `unique_id`: Identifier for the JSON object
- `received_segments`/`total_segments`: Progress tracking
- `segments`: Array of received segment data
- `last_received_timestamp`: For timeout detection

### User Integration Pattern

Users must set `current_json_processing_function` (a function pointer) to handle reassembled JSON objects. When all segments for a `unique_id` are received, the library automatically merges them and invokes this callback with the complete cJSON object.

## Memory Management

- **Dynamic allocation**: The library heavily uses `malloc()`, `realloc()`, and `strdup()` for managing segment storage
- **Caller responsibility**: Users must call `json_segments_free_segments_array()` after using segment arrays from `json_segments_split_string()`
- **Automatic cleanup**: `json_segments_merge()` calls `json_segments_delete_segments()` after processing, freeing memory for completed reassemblies
- **Memory ownership**:
  - Segment arrays returned by `json_segments_split_string()` are owned by the caller
  - Internal storage in `all_json_segments` is managed by the library
  - User callback receives a cJSON object that is deleted immediately after callback returns

## Common Gotchas

- The `max_length` parameter in `json_segments_split_string()` is the **total segment size** including JSON overhead (uid, seq, abs fields), not just the content length
- Sequence numbers are **1-indexed** (not 0-indexed)
- If `current_json_processing_function` is not set, merged JSON objects trigger an error but are still deleted (data loss)
- Duplicate segments (same uid + seq) are silently ignored
- Inconsistent `total_segments` values for the same `uid` trigger errors and reject the segment
