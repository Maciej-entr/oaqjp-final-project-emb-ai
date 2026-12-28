# Emotion detector

A small web service that finds the emotions in a sentence (anger, disgust, fear, joy and sadness) and
says which is strongest. Final project of a course in the IBM Full-Stack Software Developer programme.

| File | Job |
| --- | --- |
| `server.py` | The web service |
| `final_project/EmotionDetection` | Sends the text to IBM Watson and reads the answer |
| `test_emotion_detection.py` | Tests with one sentence for each emotion |

## Run it

```
pip install flask requests
python server.py
```

Then open `http://localhost:5000/emotionDetector?textToAnalyze=I am happy`.

The Watson address belongs to IBM's course environment, so it may not answer from elsewhere.

**Built with:** Python, Flask, IBM Watson NLP

Starter code: [ibm-developer-skills-network/oaqjp-final-project-emb-ai](https://github.com/ibm-developer-skills-network/oaqjp-final-project-emb-ai)
