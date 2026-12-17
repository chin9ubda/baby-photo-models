# baby-photo-models

아기사진 앱이 설정에서 내려받는 온디바이스 모델 파일을 두는 곳이에요. 사진은 휴대폰 밖으로 나가지 않고, 이 레포에서는 모델 파일만 받아요.

## 파일

| 폴더 | 파일 | 크기 | sha256(합친 파일) |
|---|---|---|---|
| u2net-human-v1 | u2net_human_seg.tflite | 175,988,956 바이트 | 81ce7b8b9b56948ab925b1bdace8d269d02e75fc58f482c0afde9f64df1c75f6 |

GitHub 은 100MB 넘는 파일을 받지 않아서 90,000,000 바이트씩 `.000`, `.001` 조각으로 나눠 올렸어요. 앱은 조각을 차례로 받아 이어 붙인 뒤 sha256 을 대조해요. 직접 합치려면 `cat u2net_human_seg.tflite.* > u2net_human_seg.tflite`.

## 출처와 라이선스

- `u2net_human_seg.tflite`: U²-Net 사람 분리 모델(Xuebin Qin 외, Apache License 2.0)을 rembg 배포본 `u2net_human_seg.onnx`에서 TFLite(fp32, 입력 1×320×320×3)로 바꾼 것이에요. 가중치는 고치지 않았어요.
  - 원본: https://github.com/xuebinqin/U-2-Net
  - 변환: onnxsim으로 입력 크기 고정 → onnx2tf 2.6.9. ONNX와 출력 차이 최대 1e-5.
  - Apache License 2.0 전문: https://www.apache.org/licenses/LICENSE-2.0
