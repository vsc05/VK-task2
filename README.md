# Развертывание ClickHouse в Kubernetes

## Описание
Данное решение автоматизирует развертывание ClickHouse в Kubernetes кластере.

## Требования
- Kubernetes кластер 1.19+
- Доступное хранилище для PersistentVolume

## Установка
 Создайте namespace:
   ```bash
   kubectl apply -f namespace.yaml
   kubectl apply -f pvc.yaml
   kubectl apply -f configmap.yaml
   kubectl apply -f secret.yaml
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   ```
Внутри кластера: 'clickhouse-service.clickhouse.svc.cluster.local:9000'
Снаружи: использовать port-forward:
```bash
kubectl port-forward service/clickhouse-service 8123:8123 -n clickhouse
 ```

## Создадим тестовую таблицу и проверим работу
```bash
curl -X POST -d "CREATE DATABASE IF NOT EXISTS test" http://localhost:8123/
curl -X POST -d "CREATE TABLE test.test_table (id Int32, name String) ENGINE = Memory" http://localhost:8123/
curl -X POST -d "INSERT INTO test.test_table VALUES (1, 'hello')" http://localhost:8123/
curl -X POST -d "SELECT * FROM test.test_table" http://localhost:8123/
```