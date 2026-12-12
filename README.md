# OwnPearl 0.1.3 для HiveOS и Kryptex

Форк [Nacre Miner](https://github.com/andrii-stasiuk/nacre-miner/tree/705a0605a6356747612d7a35f1b0b0b62b43e1c6) по лицензии MIT. Код SRBMiner и его бинарник не используются. Нет комиссии разработчика и переключения кошелька. Правила начислений, комиссии пула и конвертации определяет Kryptex.

[HiveOS installation archive](https://github.com/vladbegin/ownpearl/releases/download/v0.1.3/ownpearl-0.1.3.tar.gz) · [Source code](https://github.com/vladbegin/ownpearl/releases/download/v0.1.3/ownpearl-0.1.3-source.tar.gz)

GPU hashrate and live share acceptance are unverified.

## Сборка

Нужны Docker с поддержкой linux/amd64, Git внутри образа и интернет. В каталоге исходников выполните `bash build.sh`. Установочный файл появится в `out/ownpearl-0.1.3.tar.gz` после проверки сериализации доказательства и расчёта seed. Архив исходников нельзя устанавливать как майнер.

Сборка использует CUDA 12.8 и официальный [код Pearl](https://github.com/pearl-research-labs/pearl/tree/42dcf7777af880e4de14fe8334b35a76080aa64c). Архитектуры для CMP 50HX и RTX 5060 Ti — sm_75 и sm_120. Нужен драйвер, с которым все карты видны в nvidia-smi. Версии 5060 Ti с 8 и 16 ГБ используют один код. В режиме пула версии 0.1.3 матрицы уменьшены до 32768 × 4096. Процессы строят доказательства по очереди, обрабатывая одну матрицу за раз. На время подготовки и отправки шары поиск на этой карте приостанавливается. Скорость и приём шар нужно проверить на риге.

## Установка на риг

Скопируйте установочный файл в /tmp на риге. Команды для первой установки в терминале HiveOS:

```bash
mkdir -p /hive/miners/custom
tar -xzf /tmp/ownpearl-0.1.3.tar.gz -C /hive/miners/custom
/hive/miners/custom/ownpearl/bin/nacre-miner --self-test
nvidia-smi --query-gpu=index,name,memory.total,driver_version --format=csv
```

## Полётный лист

| Поле | Значение |
|---|---|
| Монета | PRL |
| Кошелёк | Ваш ID Kryptex, без имени воркера |
| Пул | Configure in miner |
| Майнер | Custom |
| Имя | ownpearl |
| Installation URL | При ручной установке архив уже распакован. Для автоматической установки нужен прямой URL установочного архива |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+tcp://prl.kryptex.network:7048` |
| Пароль | x |
| Extra config arguments | Пусто для всех карт или `--devices 0,1,2` |

Если поле шаблона пустое, укажите в Extra config arguments `--wallet ВАШ_ID.rig1`. После обновления примените полётный лист заново.

Используйте имя воркера из букв латиницы, цифр, дефиса и подчёркивания. Поддерживается также prl-ru.kryptex.network:7048. Соединение TCP без шифрования. Используйте только публичный идентификатор.

Для первой проверки укажите по очереди по одному индексу, например `--devices 0`. Убедитесь, что для каждой карты есть строка `[share] accepted` в /var/log/miner/ownpearl/ownpearl.log и начисления видны у Kryptex. Затем очистите поле дополнительных параметров. На все GPU используется одно подключение. Если есть только скорость без принятых шар, проверьте строки [share] rejected и proof/submit error. Отображаемая скорость учитывает поправку на ранг.

## Проверки исходников

- `bash tests/check_hive.sh` проверяет параметры полётного листа.
- `python3 tests/check_pool.py` имитирует обмен с пулом без CUDA и сети за пределами компьютера.
- `python3 tests/check_seeds.py` сверяет два значения с тестом Pearl V3. Нужен пакет blake3.
- `python3 check_pool.py ВАШ_ID` получает одно задание с именем owncheck и отключается без майнинга.

Поддерживается Pearl V3. При смене версии сертификата понадобится обновление. UPSTREAM.md и дополнительные README в packaging описывают оригинальный проект. Для этого форка используйте инструкции выше.

## Консоль

Первая таблица появляется примерно через 3 секунды, следующие — каждые 20 секунд. H/W показывает GH/s на ватт. A/R/S — подтверждённые, отклонённые и устаревшие шары. HiveOS получает R+S в поле отказов. Таймауты выводятся отдельно. Температура ядра и частоты берутся из nvidia-smi. Hotspot, температура памяти, напряжение и смещения частот этой версией не считываются. Задержка — сглаженный TCP RTT сокета пула. В Events поле proof_sha256 содержит первые 16 символов SHA-256 отправленного доказательства. Это не хеш победившего тайла.
