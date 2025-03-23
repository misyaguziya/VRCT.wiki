VRCT cannot handle issues caused by internet restrictions. If the automatic download of AI model weights fails due to these restrictions or other connectivity problems, you can manually download and install the necessary files.

This guide explains where to place the files and how to create the required directories if they do not already exist.

## AI Models Directory Structure (VRCT)

Below is the directory structure of VRCT:


```
C:\Users\{YourUsername}\AppData\Local\VRCT or wherever the root of the folder containing VRCT.exe is.
├── VRCT.exe
...
└── weights
    ├── ctranslate2
    │   ├── m2m100_418m        (Required)
    │   │   ├── model.bin
    │   │   ├── sentencepiece.model
    │   │   └── shared_vocabulary.txt
    │   └── m2m100_12b
    └── whisper
        ├── tiny
        ├── base              (Required)
        │   ├── config.json
        │   ├── model.bin
        │   ├── tokenizer.json
        │   └── vocabulary.txt
        ├── small
        ├── medium
        ├── large-v1
        ├── large-v2
        └── large-v3
```

## Model Download URLs
roughly speaking, VRCT needs **'CTranslate2: m2m100_418m'** and **'Whisper: base'**.

### - CTranslate2 (Translation)
> [!WARNING]
> Clicking the links below will initiate an immediate download.

- Direct Download: [m2m100_418m.zip](https://github.com/misyaguziya/VRCT-weights/releases/download/v1.0/m2m100_418m.zip)  *(Required)*
- Direct Download: [m2m100_12b.zip](https://github.com/misyaguziya/VRCT-weights/releases/download/v1.0/m2m100_12b.zip)

Alternatively, you can download the files from the [VRCT-weights v1.0.0 release page](https://github.com/misyaguziya/VRCT-weights/releases). In the "Assets" section, you will find:
- `m2m100_418m.zip` *(Required)*
- `m2m100_12b.zip`

> [!NOTE]
> These files are provided as zip archives. After downloading, unzip them and place the extracted folders in the appropriate directories as shown in the structure above.


### - Whisper (Transcription)

Download the specific Whisper models you want to use. Note that the **base** model is required.

- [tiny](https://huggingface.co/Systran/faster-whisper-tiny/tree/main)
- [base](https://huggingface.co/Systran/faster-whisper-base/tree/main) *(Required)*
- [small](https://huggingface.co/Systran/faster-whisper-small/tree/main)
- [medium](https://huggingface.co/Systran/faster-whisper-medium/tree/main)
- [large-v1](https://huggingface.co/Systran/faster-whisper-large-v1/tree/main)
- [large-v2](https://huggingface.co/Systran/faster-whisper-large-v2/tree/main)
- [large-v3](https://huggingface.co/Systran/faster-whisper-large-v3/tree/main)

For each model, download the files and place them in the appropriate folder following the directory structure above. Typical files include:
- config.json
- preprocessor_config.json
- model.bin
- tokenizer.json
- vocabulary.txt
- vocabulary.json

> [!NOTE]
> Some files might not be available for every model (probably `preprocessor_config.json`, `vocabulary.json`, or `vocabulary.txt`). If a file is missing, you can safely ignore it, probably.



---
## Still having issues?
### Check `config.json`
```json
    "CTRANSLATE2_WEIGHT_TYPE": "small",
    "WHISPER_WEIGHT_TYPE": "base",
```
Make sure these parameters match the downloaded models and are placed in the correct folder.
For example, if you want to use the Whisper model "medium" and config.json is already set as:
```json
    "WHISPER_WEIGHT_TYPE": "medium",
```
then you must download and place the medium model weights accordingly.  

btw, `CTRANSLATE2_WEIGHT_TYPE`is:  
m2m100_418m -> "small"  
m2m100_12b -> "large"  
