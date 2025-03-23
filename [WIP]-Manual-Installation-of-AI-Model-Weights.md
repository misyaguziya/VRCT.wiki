If the automatic download of AI model weights fails (due to internet restrictions or other reasons), you can manually download and place the necessary files on your system. This guide explains where to put the files and how to create the required folders if they do not already exist.

## AI models structures VRCT

```
C:\Users\{YourUsername}\AppData\Local\VRCT or wherever The root of the folder containing VRCT.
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
## Models download URLs

### CTranslate2 (Translation)
> [!WARNING]  
> It will download right away when you click the links

[Download m2m100_418m.zip](https://github.com/misyaguziya/VRCT-weights/releases/download/v1.0/m2m100_418m.zip)  

[Download m2m100_12b.zip](https://github.com/misyaguziya/VRCT-weights/releases/download/v1.0/m2m100_12b.zip)  

or download from this repo release page. [VRCT-weights v1.0.0](https://github.com/misyaguziya/VRCT-weights/releases)  
[Assets]  
`m2m100_418m.zip` (Required)  
`m2m100_12b.zip`

***

### Whisper (Transcription)
Download specific whisper models that you want to use. (There is a required model, base.)

- [tiny](https://huggingface.co/Systran/faster-whisper-tiny/tree/main)
- [base](https://huggingface.co/Systran/faster-whisper-base/tree/main) (Required)
- [small](https://huggingface.co/Systran/faster-whisper-small/tree/main)
- [medium](https://huggingface.co/Systran/faster-whisper-medium/tree/main)
- [large-v1](https://huggingface.co/Systran/faster-whisper-large-v1/tree/main)
- [large-v2](https://huggingface.co/Systran/faster-whisper-large-v2/tree/main)
- [large-v3](https://huggingface.co/Systran/faster-whisper-large-v3/tree/main)

Download these files of each models and put them to the same folder. refer to the top [AI models structures VRCT](#ai-models-structures-vrct)
> [!NOTE]  
> Some of files will be not found, you can ignore them.
> probably `preprocessor_config.json`, `vocabulary.json` or `vocabulary.txt`
- config.json
- preprocessor_config.json
- model.bin
- tokenizer.json
- vocabulary.txt
- vocabulary.json
