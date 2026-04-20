# Повторение результатов статьи 

Повторяем эксперимент из статьи

```
Bunel, R., Hausknecht, M., Devlin, J., Singh, R., & Kohli, P. (2018). 
Leveraging grammar and reinforcement learning for neural program synthesis. 
arXiv preprint arXiv:1805.04276.
```

В статье предлагается использовать обучение с подкреплением и отсев генерируемых вариантов программ путем из их исполнения и проверки синтаксиса.

Используется сгенерированный датасет [karel_dataset](https://msr-redmond.github.io/karel-dataset/).

Исходный код для начала эксперимента доступен на [Github](https://github.com/bunelr/GandRL_for_NPS).

## Шпаргалка

См. подсказки по [сложным действиям](./FAQ.md)

## Как сдавать

 - [ ] решить задания по задачам, ответы на вопросы привести в этом файле или добавить в нужном пункте ссылку на ответ
 - [ ] оформить в виде git репозитория, в котором размещены все результаты
 - [ ] прислать ссылку на репозиторий письмом
 
Пример оформления ответа

 - как оформить ответ на вопрос?
> Например вот так
 - как добавить ответ ссылкой
> вот [ссылка](./TASK.md#как-сдавать)


Для обучения моделей можно использовать Google Colab c GPU.

## Задача 1. Подготовка данных (2 балла)

### Задание 1. (1 балл)

Получите karel_dataset, найдите в нем train.json и разберитесь в его структуре.

Вопросы
 - как правильно называется формат файла train.json?
> JSON (точнее JSON Lines — одна запись на строку).
 - как взять часть из файла train.json?
> Читаем файл построчно и пишем каждую k-ю строку в выходной файл.
 - подготовьте файлы корректного формата размером 1%, 3%, 10% от оригинала train.json :white_check_mark:
 
### Задание 2. (1 балл)
 
Напишите код, который загружает данные из train.json
 
Вопросы
 - оцените объем необходимой RAM
> ~ размер данных + накладные расходы на контейнеры. Для 10% — порядка 1 ГБ.
 - реализуйте загрузку в итератор словарей (паттерн итератор) :white_check_mark:
  
## Задача 2. Подготовка репозитория (5 баллов)

### Задание 1. (1 балл)

Получите GandRL_for_NPS из github и смерджите его в этот репозиторий (см. [как это сделать](./FAQ.md#как-объединить-репозитории) в FAQ.md)

Вопросы
 - на каком языке реализован?
> Python 2.7.
 - что нужно сделать для установки эксперимента и зависимостей?
> Ubuntu 18.04 + Python 2.7, поставить пакеты в порядке из `setup.py`: `tqdm 4.64.1`, `numpy 1.14.0`, `torch 0.3.1`, `torchvision 0.2.0`, `matplotlib 2.1.2`.
 - где должны быть размещены данные?
> В любом каталоге, путь указывается флагами `--train_file/--val_file/--vocab`.
 - что нужно сделать для запуска эксперимента, как указать параметры и какие значения выбрать?
> Команды из [README](https://github.com/abel-03/labw_gandrl_nps/blob/master/README.md#evaluation): сначала supervised, затем fine-tune через RL. Использовал:
> `train_cmd.py --kernel_size 3 --conv_stack "64,64,64" --fc_stack "512" --tgt_embedding_size 256 --lstm_hidden_size 256 --nb_lstm_layers 2 --signal supervised --nb_ios 5 --nb_epochs 100 --optim_alg Adam --batch_size 64 --learning_rate 1e-4 --use_cuda [--use_grammar | --learn_syntax --beta 1e-5]`,
> `train_cmd.py --signal rl --environment BlackBoxGeneralization --nb_rollouts 25 --init_weights <path> --nb_epochs 5 --batch_size 8 --learning_rate 1e-5 --use_cuda`,
> `train_cmd.py --signal beam_rl --rl_beam 8 --rl_inner_batch 4 --rl_use_ref --init_weights <path> --nb_epochs 5 --batch_size 8 --learning_rate 1e-5 --use_cuda`.
 - что нужно сделать для проверки обученной модели?
> Запустить `eval_cmd.py --model_weights <path> --vocabulary <path> --dataset <path> --eval_nb_ios 5 --eval_batch_size 8 --beam_size 64 --top_k 10 --use_cuda [--use_grammar]`.

### Задание 2. (1 балл)
 
Загрузите 1% от train.json и остальные файлы из karel_dataset
 
Вопросы
 - зачем нужны файлы *.thdump в папке датасета?
> Кэш подготовленных тензоров и индексов для обучения.
 - что содержит new_vocab?
> Словарь токенов языка Karel: один токен — одна команда.
 - где находится датасет для контроля и для теста?
> `./1m_6ex_karel/val.json` и `./1m_6ex_karel/test.json`.
 - как устроен экземпляр данных для обучения?
> IO-пары (состояния поля Karel), эталонная последовательность токенов программы и её AST.

### Задание 3. (1 балл)

Проведите эксперимент с 1% данных

Вопросы
 - как указать вид модели?
> Флагами архитектуры (`--kernel_size`, `--conv_stack`, `--fc_stack`, `--tgt_embedding_size`, `--lstm_hidden_size`, `--nb_lstm_layers`) и флагом `--signal` (`supervised`, `rl`, `beam_rl`).
 - какие ошибки возникли при запуске и как вы их устранили?
> Нехватка VRAM (лечится уменьшением `--batch_size` и `--rl_beam`) и переобучение (подбором learning rate и числа эпох).
 - сколько эпох вы провели?
> Supervised — 100, RL fine-tune — 5 (как в статье).
 - где сохранены результаты и логи эксперимента?
> `exps/*/logs.txt`; полные логи в [train_results](https://github.com/abel-03/labw_gandrl_nps/tree/master/train_results).
 - какого качества получен результат?
> exactmatch — 22.36, fullgeneralize — 32.68, semantic — 33.64, syntax — 100.0.
 
3а. Оператор m += 1 имеет другое значение, чем m = m + 1. Также воспользуйтесь явным приведением типов
 
3б. Из-за разных версий torch может потребоваться адаптировать код проекта. Например, для получения значения из тензора размером 1 нужно вызывать ``item()`` вместо ``[0]``

3в. Удалите кэши данных перед запуском

3г. Попробуйте заменить tqdm на progressbar2, см. [вот это сообщение](https://github.com/tqdm/tqdm/issues/613) или установить версию 2018 года.

3д. После обновления кода не забывайте установить повторно через setup.py

 
### Задание 4. (1 балл)
 
Сделайте свой клон репозитория с исправлениями, добавьте архивы подготовленных данных 1%, 3%, 10% на файлообменник с доступом по прямой ссылке
> https://1drv.ms/f/s!ApBW31nGS260gQQpOTQFI3R_sMPC
>
>train1.json.xz:  https://9bqnyg.dm.files.1drv.com/y4mzbAoBFO-HKhAcSE-vjXaoRIpbb111wG4puvTD6uk777n2qaJeGpOoRIn-lA5ovhKOqK784nBgiTw8p2xpN7YnmeI0i0SKCWNtjSSSIWyRvQn-1FTVADfyPHU46x1n3sG3sikPpKZ4DsDZ6S9vMyERKy3k4Fy1ITOf_UfmOSwZ3d4aUIQT958FmKg3tommi2MHmW5jFF3ec4H0zrf69RY9w
>
>train3.json.xz:  https://9bqnyg.dm.files.1drv.com/y4mZYGQBIA7gqZkpQtZUug9U8tBoO_Zp1ReI7qIj8xuG-d6_tw46kFcL5F19lyBqAdNYvHDhHr_oIcFN0cm2BI2lTwjZgjZGApIEn8fpZ0UQ4XZrhAx7c-Pa1WI8OWZejDW7eLuTC2qnjX48_YpgCUH3V2R9KYKRhx6sVRWonSFch7f4zveEwkjTQxFooBVPaEjm0F272eXcC2rerWlMQ_D0Q
>
>train10.json.xz:  https://9bqnyg.dm.files.1drv.com/y4m93Lmtvt-2B2_EMYvejhW0uKM66kqjNFmJy_6LZpE3Bu8zjGbPL_Hd8aAnVRW-zZr9kZha_FSWUKfB1U5YqXLBfCNaHNzOhlodmrKVrlqqn2FKUHyBC4qgGEAyS01jPd2ZiKyOYKdCyx28lnCuR4IufW4nqx26JNL_pGra-ZYqGWqqPxD2om6LyFAA3vhnI6v5QQhKgFWK6957LTv0tGz_g
 
Вопросы
 - как получить данные по ссылке из командной строки?
> `wget {url}`.
 - где находится ваш репозиторий?
> https://github.com/abel-03/labw_gandrl_nps.git

### Задание 5*. (1 балл)

Подключите журналирование кривых обучения и промежуточных результатов в [TensorboardX](https://github.com/lanpa/tensorboardX). :white_check_mark:
Для этого нужно использовать SummaryWriter для сохранения промежуточных значений функции потерь внутри цикла обучения. Например, после каждого минибатча или 100 миниматчей. 

Логи сохранять в подпапку ``runs`` папки эксперимента в ``./exps/*``

Для использования установить Tensorboard и указать данную папку в качестве исходной.
  
## Задача 3. Анализ и повторение результата (3 балла)

### Задание 1. (1 балл)

Проведите эксперименты для 1%, 3%, 10% данных для MLE (supervised), RL_beam и обучаемой и предзаданной моделью синтаксиса

Вопросы
 - сколько времени заняло проведение эксперимента, какие ресурсы использовали?
> ~4 суток чистого GPU-времени на личном ПК, суммарно ~месяц с подбором параметров.
 - какого качества удалось достичь?

| Тестируемая сеть | exactmatch | fullgeneralize | semantic | syntax |
| :--- | :---: | :---: | :---: | :---: |
|1_learn_reinforce | 14.16 | 19.68 | 20.12 | 100.0 |
|1_learn_beam | 21.12 | 29.92 | 30.8 | 100.0 |
|1_man_reinforce | 21.76 | 31.4 | 32.4 | 100.0 |
|1_man_beam | 22.36 | 32.68 | 33.64 | 100.0 |
|3_learn_reinforce | 27.0 | 40.88 | 41.96 | 100.0 |
|3_learn_beam | 29.68 | 45.08 | 46.4 | 100.0 |
|3_man_reinforce | 31.36 | 48.76 | 50.24 | 100.0 |
|3_man_beam | 31.64 | 49.84 | 51.2 | 100.0 |
|10_learn_reinforce | 35.24 | 55.28 | 56.92 | 100.0 |
|10_learn_beam | 37.32 | 59.64 | 61.56 | 100.0 |
|10_man_reinforce | 38.04 | 60.64 | 62.28 | 100.0 |
|10_man_beam | 41.44 | 65.56 | 67.68 | 100.0 |

 - приведите 10 примеров синтеза программы для karel обученной моделью :white_check_mark:

Начните с MLE и используйте обученную таким образом модель для RL в качестве начального приближения.
См. подробнее в репозитории проекта.

### Задание 2. (2 балла)

Подготовьте слайды по эксперименту: 
1. название статьи и постановка задачи (по статье, формулы) :white_check_mark:
2. использованные данные (ссылка и как готовили) :white_check_mark:
3. постановка эксперимента (репо и команды запуска) :white_check_mark:
4. таблица с результатами (сводная) :white_check_mark:

Вопросы
 - сравните с результатами для Small dataset из статьи, удалось ли повторить их результаты?
 - как влияет выбор алгоритма контроля корректности программы на качество, в зависимости от размера?


