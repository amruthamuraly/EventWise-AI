# EventWise AI – Internal Company Knowledge Assistant

## Project Overview
EventWise AI is a prototype of an AI-powered internal knowledge assistant designed for an experiential events company. It helps employees retrieve useful information from past event records, vendor details, payment policies and project documents through natural-language questions.

## Problem Statement
Company knowledge is often scattered across documents and employee records. Finding information about previous events, vendor rates and project experiences can take time and lead to repeated work.

EventWise AI demonstrates how this information can be made easier to search and access.

## Key Features
- Searches information across five sample company documents.
- Uses TF-IDF to identify relevant documents.
- Uses Google's Gemini API to generate natural-language answers.
- Provides source document references with answers.
- Avoids guessing when requested information is unavailable.
- Distinguishes between historical and updated vendor rates.

## Technologies Used
- Python
- Google Colab
- Scikit-learn
- TF-IDF
- Google Gemini API

## How It Works
1. Loads the sample company documents.
2. Converts document content into searchable TF-IDF representations.
3. Retrieves relevant documents based on the employee's question.
4. Sends the retrieved information to Gemini.
5. Generates a document-grounded answer with source references.

## Sample Use Cases
- Finding negotiated vendor rates from previous events.
- Checking vendor payment policies.
- Learning from previous event challenges.
- Retrieving information about past product launches.
- Identifying when information is missing from the available documents.

## Limitations
This is a small prototype built using five sample documents. It is not connected to a real company Google Drive, email or WhatsApp system. Retrieval accuracy and date-sensitive answers require further testing.

## Future Improvements
- Google Drive integration.
- Role-based access control.
- Support for PDF, PowerPoint and Excel files.
- Improved semantic search using embeddings.
- Automated document updates.
- A user-friendly chat interface.

## Project Status
Prototype developed and tested using six sample questions as part of an AI internship assignment.

**Note:** The sample company documents are fictional and created for demonstration purposes.
