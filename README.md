# EXPT-5-Speech-Recognition-using-Python

# AIM: 

# To perform and verify speech recognition using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
!pip install SpeechRecognition pydub
import speech_recognition as sr
from pydub import AudioSegment
from pydub.silence import split_on_silence

# Path to your audio file (upload your prajesh.wav to the Colab files section)
audio_file_path = '/content/prajesh.wav'
r = sr.Recognizer()

# Load the audio file
with sr.AudioFile(audio_file_path) as source:
    print("Reading audio file...")
    audio = r.record(source) # read the entire audio file
    print("Attempting to recognize speech...")
    try:
        text = r.recognize_google(audio)
        print("Recognized Text:")
        print(text)
    except sr.UnknownValueError:
        print("Google Speech Recognition could not understand audio")
    except sr.RequestError as e:
        print(f"Could not request results from Google Speech Recognition service; {e}")

# OUTPUT: 
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/0948ed09-c18b-45c7-98cd-364dc405e100" />
<img width="447" height="108" alt="Screenshot 2026-12-09 122119" src="https://github.com/user-attachments/assets/b31af244-3216-431e-a37a-5f6d0f22a27c" />


# RESULT: 
Thus the speech recognition using SCILAB was performed and verified.
