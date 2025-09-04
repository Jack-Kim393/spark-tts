# Spark-TTS 실행 매뉴얼

이 문서는 Spark-TTS 프로젝트를 실행하는 방법을 안내합니다.

## 사전 준비

1.  **Conda 환경 설정:**
    *   Python 3.12 버전으로 `sparktts`라는 이름의 Conda 환경을 생성합니다.
    ```sh
    conda create -n sparktts -y python=3.12
    conda activate sparktts
    ```

2.  **필수 라이브러리 설치:**
    *   `requirements.txt` 파일을 이용하여 필요한 라이브러리를 설치합니다.
    ```sh
    pip install -r requirements.txt
    ```

3.  **사전 학습 모델:**
    *   `pretrained_models/Spark-TTS-0.5B` 디렉토리에 모델 파일들이 위치해 있는지 확인합니다.

## 실행 방법

### 1. CLI (Command Line Interface)

*   **간편 실행:**
    *   `example` 디렉토리의 `infer.sh` 스크립트를 실행합니다.
    ```sh
    cd example
    bash infer.sh
    ```

*   **직접 실행:**
    *   `cli.inference` 모듈을 직접 실행하여 음성을 합성할 수 있습니다.
    ```sh
    python -m cli.inference \
        --text "합성할 텍스트를 입력하세요." \
        --device 0 \
        --save_dir "결과 오디오 저장 경로" \
        --model_dir pretrained_models/Spark-TTS-0.5B \
        --prompt_text "프롬프트 오디오의 텍스트" \
        --prompt_speech_path "프롬프트 오디오 파일 경로"
    ```

### 2. Web UI

*   `webui.py`를 실행하여 웹 기반 UI를 시작할 수 있습니다.
    ```sh
    python webui.py --device 0
    ```
*   웹 UI를 통해 '목소리 복제(Voice Cloning)' 및 '목소리 생성(Voice Creation)' 기능을 사용할 수 있습니다.
