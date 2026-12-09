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

# Path to your audio file (upload your sakthi.wav to the Colab files section)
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
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/e8e80fca-f430-4dfa-bdcc-198a8cbbb88f" />


# RESULT: 
Thus the speech recognition using SCILAB was performed and verified.
