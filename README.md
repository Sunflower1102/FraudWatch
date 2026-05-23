# 🔍 FraudWatch

Hệ thống phát hiện gian lận thẻ tín dụng thời gian thực, kết hợp 3 mô hình deep learning chạy song song trên backend Java/Spring Boot.

## Models

| Model | Nhiệm vụ |
|-------|----------|
| MLP Binary | Phân loại fraud / normal |
| Autoencoder | Anomaly detection qua reconstruction error |
| Multiclass | Phân loại 5 loại gian lận |

Model train bằng Python/Keras trên Kaggle GPU T4, dataset [CreditTransAct](https://data.mendeley.com/datasets/y64bbnm2s3/1) (~15M giao dịch), export `.h5` để DL4J import.

## Stack

- **Train:** Python · Keras 2 · TensorFlow · Kaggle GPU T4
- **Serve:** Java 11 · Spring Boot 2.7 · Deeplearning4j 1.0.0-M2.1

## Chạy nhanh

```bash
cd java-app
mvn clean package -DskipTests
java -Xmx4g -jar target/fraud-detection-dl4j-1.0.0.jar
```

Mở `http://localhost:8080` — giao diện hỗ trợ phân tích từng giao dịch, CSV batch, và stream realtime.

## API

```bash
curl -X POST http://localhost:8080/api/predict \
  -H "Content-Type: application/json" \
  -d '{"amount": 95000000, "ipAddressType": "tor", "cvvMatchStatus": "mismatch"}'
```

## Yêu cầu

- Java 11, Maven 3.6+, RAM ≥ 4GB
- File `models/` cần có: `fraud_mlp.h5`, `fraud_ae.h5`, `fraud_mc.h5`, `scalers.json`
