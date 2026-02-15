# Real-time Audio Intelligence Pipeline

## Project Description
This project implements an end-to-end pipeline for real-time audio intelligence, designed to process customer support calls. It leverages advanced AI models for audio transcription, natural language processing (NLP) for sentiment analysis and entity extraction, and a vector database for efficient storage and semantic search of call data.

## Features
- **Whisper ASR Integration**: Transcribes audio files into text using OpenAI's Whisper Automatic Speech Recognition (ASR) model.
- **Sentiment Analysis**: Analyzes the emotional tone of transcribed conversations to identify positive, negative, or neutral sentiments.
- **Entity Extraction**: Identifies and extracts key entities (e.g., organizations, persons, locations) from the call transcripts.
- **Vector Database**: Stores transcribed text and extracted insights in a ChromaDB vector store, enabling semantic search and retrieval of similar calls.
- **FastAPI**: Provides a robust and scalable API for uploading audio files, triggering the analysis pipeline, and querying processed call data.

## Technologies Used
- **Python**: The primary programming language for the entire pipeline.
- **FastAPI**: For building the web API.
- **Whisper (OpenAI)**: For high-accuracy audio transcription.
- **Hugging Face Transformers**: For sentiment analysis and named entity recognition (NER).
- **ChromaDB**: As the vector database for storing embeddings and enabling semantic search.
- **Pydantic**: For data validation and settings management.
- **Uvicorn**: ASGI server for running the FastAPI application.

## Setup and Installation

### Prerequisites
- Python 3.8+
- `pip` (Python package installer)

### 1. Clone the repository
```bash
git clone https://github.com/your-username/audio-intelligence-pipeline.git
cd audio-intelligence-pipeline
```

### 2. Create a virtual environment and install dependencies
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
pip install -r requirements.txt
```

### 3. Download Whisper models (optional, done automatically on first use)
Whisper models are downloaded automatically when `AudioTranscriber` is initialized. However, you can pre-download them if you prefer:
```python
import whisper
whisper.load_model("base") # or "small", "medium", "large"
```

## Usage

### Running the API Server
To start the FastAPI application, navigate to the project root and run:
```bash
uvicorn src.app:app --host 0.0.0.0 --port 8000 --reload
```
The API documentation will be available at `http://localhost:8000/docs`.

### Processing an Audio Call
Use the `/process-call` endpoint to upload an audio file. The API will transcribe, analyze, and store the call data.

**Example using `curl`:**
```bash
curl -X POST "http://localhost:8000/process-call" \
  -H "accept: application/json" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/your/audio.wav;type=audio/wav"
```
Replace `/path/to/your/audio.wav` with the actual path to your audio file.

### Searching for Calls
Use the `/search` endpoint to semantically search through stored call transcripts.

**Example using `curl`:**
```bash
curl -X POST "http://localhost:8000/search" \
  -H "accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"query": "customer is angry", "n_results": 3}'
```

## Project Structure
```
audio_intelligence_pipeline/
├── src/
│   ├── __init__.py
│   ├── app.py             # FastAPI application and API endpoints
│   ├── transcriber.py     # Audio transcription with Whisper
│   ├── analyzer.py        # Sentiment analysis and entity extraction
│   └── vector_store.py    # ChromaDB integration for vector storage
├── data/                  # Directory for vector database and other data files
├── tests/                 # Unit and integration tests
├── docs/                  # Project documentation
├── requirements.txt       # Python dependencies
└── README.md              # Project overview and setup instructions
```

## Future Enhancements
- **Real-time Streaming**: Implement real-time audio processing instead of file uploads.
- **Speaker Diarization**: Identify and separate different speakers in the audio.
- **Customizable NLP Models**: Allow users to configure or fine-tune NLP models.
- **User Interface**: Develop a simple web UI for easier interaction.
- **Authentication and Authorization**: Secure API endpoints for production use.
- **Scalability**: Optimize for large-scale deployments using message queues and distributed processing.

## License
This project is licensed under the MIT License - see the LICENSE file for details. (Note: A LICENSE file will be added later.)
