# Blitz API - Reverse Phone to Person Lookup

A Node.js script to enrich phone numbers with person data using the Blitz API. Supports single phone lookups, CSV files, and text files with concurrent processing.

## Features

- ✅ Single phone number lookups
- ✅ Batch processing from CSV files
- ✅ Batch processing from text files
- ✅ Concurrent API requests with configurable workers
- ✅ Automatic retry logic with exponential backoff
- ✅ CSV output with comprehensive person data
- ✅ LinkedIn profile information
- ✅ Current job details

## Prerequisites

- Node.js v18+ (uses native `fetch`)
- Blitz API key ([Get one here](https://blitz-api.ai))

## Installation

1. Clone this repository
2. No additional dependencies required (uses Node.js built-ins)

## Setup

Set your Blitz API key as an environment variable:

```bash
# Windows (PowerShell)
$env:BLITZ_API_KEY="your-api-key-here"

# Windows (CMD)
set BLITZ_API_KEY=your-api-key-here

# Linux/Mac
export BLITZ_API_KEY="your-api-key-here"
```

Or pass it directly via command line:
```bash
node reverse-phone-to-person.js --apiKey "your-api-key-here" --phone "+1234567890"
```

## Usage

### Single Phone Lookup

```bash
node reverse-phone-to-person.js --phone "+1234567890"
```

### Batch from CSV

```bash
node reverse-phone-to-person.js --input "path/to/phones.csv" --column "phone"
```

### Batch from Text File

```bash
node reverse-phone-to-person.js --input "path/to/phones.txt"
```

### Advanced Options

```bash
# Custom concurrency (default: 3)
node reverse-phone-to-person.js --input "phones.csv" --concurrency 5

# Custom output directory
OUTPUT_DIR="./my-results" node reverse-phone-to-person.js --phone "+1234567890"
```

## Output

Results are saved as CSV files in the `output/` directory (or your custom `OUTPUT_DIR`) with timestamped filenames:

```
output/reverse_phone_to_person_2026-01-14_05-30-56-917.csv
```

### Output Fields

- Basic info: `first_name`, `last_name`, `full_name`, `headline`, `about_me`
- Location: `location_city`, `location_state_code`, `location_country_code`
- LinkedIn: `linkedin_url`, `connections_count`, `profile_picture_url`
- Current job: `current_job_title`, `current_company_linkedin_url`, `current_company_linkedin_id`, `current_job_start_date`, `current_job_end_date`, `current_job_is_current`
- Status: `found`, `error_status`, `error_message`

## Configuration

Edit these constants in the script if needed:

```javascript
const OUTPUT_DIR = process.env.OUTPUT_DIR || path.join(__dirname, 'output');
```

## Error Handling

- Automatic retry on rate limits (429) and server errors (5xx)
- Exponential backoff: 1.5s, 3s, 6s, up to 15s
- Failed requests logged with error details in CSV

## License

MIT

## API Documentation

For more details about the Blitz API, visit: https://blitz-api.ai/docs
