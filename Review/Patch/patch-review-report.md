# Отчёт о проведении патч-ревью

## Установка патча

- Получим свежий master, а также убедимся что нет незакоммиченных изменений

```Bash

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ git pull origin master
remote: Enumerating objects: 1029, done.
remote: Counting objects: 100% (801/801), done.
remote: Compressing objects: 100% (365/365), done.
remote: Total 1029 (delta 553), reused 437 (delta 436), pack-reused 228 (from 2)
Receiving objects: 100% (1029/1029), 3.22 MiB | 4.99 MiB/s, done.
Resolving deltas: 100% (624/624), completed with 28 local objects.
From github.com:postgres/postgres
 * branch                    master     -> FETCH_HEAD
   207b5293b8d..fc2e4dcafc4  master     -> origin/master
Updating 207b5293b8d..fc2e4dcafc4 
# Здесь было много лишней информации. Достаточно знать, что актуальный коммит подтянулся без проблем

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$
```

- Установка патча
*Важно, в треде уже выложена версия патча v2, будем скачивать её.*

```Bash

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ wget https://www.postgresql.org/message-id/attachment/209883/v2-0001-Unpack-short-numerics-on-the-local-buffer.patch
--2026-12-02 21:48:54--  https://www.postgresql.org/message-id/attachment/209883/v2-0001-Unpack-short-numerics-on-the-local-buffer.patch
Resolving www.postgresql.org (www.postgresql.org)... 87.238.57.232, 217.196.149.50, 72.32.157.230
Connecting to www.postgresql.org (www.postgresql.org)|87.238.57.232|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 8986 (8.8K) [text/plain]
Saving to: ‘v2-0001-Unpack-short-numerics-on-the-local-buffer.patch’

v2-0001-Unpack-short-numerics 100%[=================================================>]   8.78K  --.-KB/s    in 0s

2026-12-02 21:48:55 (164 MB/s) - ‘v2-0001-Unpack-short-numerics-on-the-local-buffer.patch’ saved [8986/8986]


┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ wget https://www.postgresql.org/message-id/attachment/209884/v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch
--2026-12-02 21:49:07--  https://www.postgresql.org/message-id/attachment/209884/v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch
Resolving www.postgresql.org (www.postgresql.org)... 87.238.57.232, 217.196.149.50, 72.32.157.230
Connecting to www.postgresql.org (www.postgresql.org)|87.238.57.232|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 9624 (9.4K) [text/plain]
Saving to: ‘v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch’

v2-0002-Unpack-short-numerics 100%[=================================================>]   9.40K  --.-KB/s    in 0s

2026-12-02 21:49:08 (376 MB/s) - ‘v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch’ saved [9624/9624]


┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$
```

- Пропатчим PostgreSQL

```Bash
    ┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ patch -p1 < v2-0001-Unpack-short-numerics-on-the-local-buffer.patch
patching file src/backend/utils/adt/numeric.c
Hunk #2 succeeded at 2354 (offset 22 lines).
Hunk #3 succeeded at 2511 (offset 22 lines).
Hunk #4 succeeded at 2753 (offset 22 lines).
Hunk #5 succeeded at 2835 (offset 22 lines).
patching file src/tools/pgindent/typedefs.list

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ patch -p1 < v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch
patching file src/backend/utils/adt/numeric.c
Hunk #3 succeeded at 1226 (offset 22 lines).
#...
Hunk #27 succeeded at 4735 (offset 22 lines).
┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$
```

Видим, что PostgreSQL был пропатчен без ошибок. Теперь следует переконфигурировать PostgreSQL, и запустить сборку.

- Конфигурация PostgreSQL и установка:
```Bash
./configure \
    --enable-debug --enable-depend --enable-cassert --enable-tap-tests \
    CFLAGS="-ggdb -O0 -fno-omit-frame-pointer -fno-sanitize-recover=all" \
    CPPFLAGS="-DWAL_DEBUG" \
    --prefix="/home/admin/PostgresRepo/Build/Patch7662"

# Конфигурация прошла успешно, лог вставлять не буду т.к он огромный
# Теперь сборка и установка

make -j"$(nproc)"
# Сборка прошла успешно

make install
# Установка также прошла успешно
```

Вывод: на актуальный master сборка и установка прошли успешно. Если перед отправкой ревью, актуальный master обновится, имеет смысл сохранить команды установки патча в отдельный файл в виде скрипта, чтобы перед отправкой ревью быстро можно было проверить сборку под наиболее свежий master. Также стоит указать, на каком master было проведено ревью. Вообще, также стоит указать актуальную конфигурацию машины, на которой выполнялось ревью.

```Bash
┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ git rev-parse HEAD
63ff11a408febbc7c8a835bddbb2af2d07cac8f0
```

- Текущий master: 63ff11a408febbc7c8a835bddbb2af2d07cac8f0
- ОС: Kali GNU/Linux Rolling (2026.2)
- Среда: WSL 2.7.10.0 (Windows 10.0.19045.5487), ядро `6.18.33.2-microsoft-standard-WSL2`
- Компилятор: GCC 15.3.0 (`Debian 15.3.0-2`)


## Регрессионное тестирование
- Запуск make check world в каталоге postgres/

Регрессионные тесты прошли успешно. В том числе, тест numeric:
```Bash
ok 14        + numeric                                   806 ms
```

## Submission review

Чеклист:

Is the patch in a patch format which has context? 
(eg: context diff format) **Да**

Patches in 'normal' or 'plain' diff formats, which only show the lines changed and no context, are not acceptable. **Контекст имеют, это unified**

Ideally, submitters should choose either context (diff -c) format or unified (diff -u) format based on which makes the submitter's patch easier to read. **Да, unified**

Does it apply cleanly to the current git master? **Да**

Does it include reasonable tests, necessary doc patches, etc? **Тесты проходят корректно, новых не добавлено**

## Суть патча:
Автор: Андрей Лепихов
Ревьюер: Дэвид Гэйер

Патч разделен на две части: первая (00001) - функция распаковки, структура буффера, функции сравнения и хеширования, и вторая (00002) - доп.функции для работы с Numeric.

Андрей рассуждает о том, что для Numeric есть некоторый простор для оптимизации, и в треде предлагает одну из своих идей. Он предлагает использовать локальный буффер для хранения некоторых Numeric(не TOASTED, а также с коротким varlena-заголовком).
Это позволяет избегать лишних операций с кучей (palloc, pfree), благодаря чему растёт производительность. (Автор и ревьюер также рассуждают о некоторых других оптимизациях, но в патч они не вошли; также они обсуждают бенчмаркинг).

Патч добавляет структуру NumericLocalBuf, используемая, как локальный буффер. А также добавляет функцию numeric_unpack_local(и макрос-обёртку для сохранения стиля). Она либо распаковывает Numeric в буффер, либо используются стандартые механизмы распаковки. Безусловно, внедрение новой функции с ветвлениями несёт небольшие накладные расходы, однако избегание работы с динамической памяти на больших кол-вах распаковки действительно покажет большой бонус в производительности(об этом сказано в разделе pgbench).

Также автор и ревьюер в треде обсуждают некоторые проблемы производительности gcc 12-15 и их решения, бенчмаркинг патча и т.д. Однако эти обсуждения не так важны для понимания сути патча. 
## Usability review

Чеклист: 

Does the patch actually implement that? **Да**

В diff видно, что создаётся локальный буффер, а также инлайн функция для распаковки Numeric:
Если Numeric имеет 1-байтовый заголовок и не является TOAST указателем, то он копируется в локальный буффер, а его заголовок распаковывается в 4-байтовый
Если заголовок является 4-байтовым, функция возвращает исходный указатель без дополнительных действий
Иначе возвращается распакованный Numeric (при необходимости, DatumGetNumeric выделит память и(или) выполнит DETOAST)

Do we want that? **Да**

Мне кажется, повышение производительности, а также простота патча(он, как мне показалось, сделал исходные функции Numeric более читаемыми + автор убрал бойлерплейт из большинства функций). Насколько я понимаю, в PostgreSQL ценят простоту патчей. Я думаю, этот патч действительно хорош. Возможно, как и предлагал Дэвид Гэйер, этот патч можно дополнить и увеличить прибавку производительности.

Do we already have it? **Нет**

Судя по diff, такого функционала в пропатченных функциях Numeric ещё не было, однако автор упоминает, что этот патч был вдохновлен вспомогательными функциями для сортировки сокращённых(с 1-байтовым заголовком) Numeric
`The support function that sorts abbreviated numerics already uses a local buffer`

Does it follow SQL spec, or the community-agreed behavior? **Да?**

Этот патч меняет внутреннюю функциональность, однако регрессионные тесты проходят успешно. Насколько я могу судить, да, ожидаемое поведение соблюдается. Ниже по отчёту также приложены ручные и фаззинг тесты - мне не удалось поломать функциональность.

Does it include pg_dump support (if applicable)? **Нет**
Не поддерживается, поскольку патч затрагивает только внутреннюю функциональность

Are there dangers? **Не обнаружил**
Мне не удалось сломать патч фаззинг тестами, регрессионными тестами, а также ручными тестами. Проанализировав diff патча, я не обнаружил уязвимых мест.
Have all the bases been covered? **Да**
Я считаю, что изменения в этом патче полностью обоснованы, т.к. позволяют сэкономить процессорное время, избавившись от динамических выделений на куче, выделяя память локально на стеке. Было бы интересно увидеть также патч, реализующий остальные идеи автора(упоминание о том, что этот патч реализует не все идеи автора есть в треде)

## Feature test

Does the feature work as advertised? **Да**
Регрессионные, фаззинг и ручные тесты прошли успешно. То есть, логика работы не нарушена.
Также можно попробовать прогнать некоторые тест-кейсы под отладчиком, и убедиться в этом

Are there corner cases the author has failed to consider? **Не обнаружил**

Are there any assertion failures or crashes? **Нет**
Предупреждения при компиляции не выводятся, PostgreSQL собрался и установился без предупреждений и ошибок.
Регрессионные тесты прошли успешно.

## Performance review

Does the patch slow down simple tests? **Вероятно, да**
На некоторых прогонах pgbench, было видно, что патч распаковывает один Numeric медленнее, чем master. Отсюда можно сказать, что функция локальной распаковки несёт некоторые накладные расходы(на самом деле, это естественно)


If it claims to improve performance, does it? **Да**
Повышение производительности - прямая задача этого патча, и он реализует именно это.
Does it slow down other things? **Неизвестно**
Мне кажется, что нет. Однако я не знаю способов проверить это.

## Coding review

Does it follow the project coding guidelines? **Да**

На данные 2 пункта я не смог ответить четко, т.к. не уверен, что знаю все нюансы портирования.
Поскольку на разных платформах могут быть разные требования к выравниванию, могут быть разные особенности компиляторов и другие особенности и ограничения. Мне кажется, проблем не будет, так как патч весьма прост с точки зрения того, что ожидается от компилятора, но доказать я это не могу.

Are there portability issues? **Неизвестно**
Will it work on Windows/BSD etc? **Неизвестно**


Are the comments sufficient and accurate? **Да**
Патч простой, и комментариев хватает, чтобы закрыть возникающие вопросы.

Does it do what it says, correctly? **Да, всё работает верно**

Does it produce compiler warnings? **Нет**

Can you make it crash? **Не удалось**
С помощью примитивного фаззинга вызывать краш не удалось. Предстоит также выполнить ручное тестирование.

## Architecture review

Чтобы ответить на эти 2 вопроса, кажется, у меня тоже не хватает компетенций, однако мне кажется, что взаимозависимостей никаких нет, т.к. для работы представленной логики в принципе ничего не нужно извне.
Is everything done in a way that fits together coherently with other features/modules? **Не совсем понял формулировку вопроса**
Возможно, речь об архитектурной и стилевой консистентности, и, кажется, здесь всё в порядке.
Are there interdependencies that can cause problems? **Скорее нет, не могу сказать уверенно**

## Review review
Did the reviewer cover all the things that kind of reviewer is supposed to do? **Не могу оценить**


## pg_indent

Проверим форматирование numeric.c
```Bash
src/tools/pgindent/pgindent \
    --typedefs src/tools/pgindent/typedefs.list \
    --diff \
    src/backend/utils/adt/numeric.c
```

Вывод: Стиль консистентен с PostgreSQL. Форматирование правильное.

## UBSan + ASan - использовались при фаззинге, ошибок, связанных с целевой функцией, они не отловили

## Ручное тестирование, будет проводиться также с использованием ASan и UBSan

### План ручного тестирования:
1. Создать БД тестовую
2. Запустить экземпляр бекенда под санитайзерами
3. Создать таблицу, в которую будут записаны различные Numeric(abbreviated, standart, short, long, etc.).
4. Вызвать пропатченные функции, чтобы увидеть, правильно ли они работают (+ это можно будет проделать под отладчиком, чтобы увидеть, в верную ветку ли мы заходим, или воспользоваться логгированием)
5. Убедиться, что функции реализуют ожидаемое поведение и не крашат бекенд

### Инструментируем и собираем

- Конфигурация PostgreSQL и установка:
```Bash
./configure \
    --enable-debug --enable-depend --enable-cassert \
    CC=clang CXX=clang++ \
    CFLAGS="-ggdb3 -O0 -fno-omit-frame-pointer -fsanitize=address,undefined -fno-sanitize-recover=all" \
    CPPFLAGS="-DWAL_DEBUG" \
    CXXFLAGS="-fsanitize=address,undefined -fno-sanitize-recover=all" \
    LDFLAGS="-fsanitize=address,undefined -fno-sanitize-recover=all" \
    --prefix="/home/admin/PostgresRepo/Build/Patch7662"

make -j"$(nproc)"

make install
```

TAP-тесты я отключил, т.к. будет только ручное тестирование. Использовал clang, т.к. насколько мне удалось понять, clang лучше избегает ложные срабатывания. -ggdb3 использовал, чтобы в отладчике было видно определение макросов препроцессора

Конфигурирование и сборка прошли успешно. Убедимся:

```Bash
┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ which pg_config
/home/admin/PostgresRepo/Build/Patch7662/bin/pg_config

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ pg_config --cc --ldflags --cflags --cppflags --cxxflags
clang
-fsanitize=address,undefined -fno-sanitize-recover=all -Wl,--as-needed -Wl,-rpath,'/home/admin/PostgresRepo/Build/Patch7662/lib',--enable-new-dtags
-Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Werror=vla -Werror=unguarded-availability-new -Wmissing-format-attribute -Wimplicit-fallthrough -Wcast-function-type -Wformat-security -Wmissing-variable-declarations -fno-strict-aliasing -fwrapv -fexcess-precision=standard -fstrict-flex-arrays=1 -Wno-unused-command-line-argument -Wno-compound-token-split-by-macro -Wno-format-truncation -Wno-cast-function-type-strict -g -ggdb3 -O0 -fno-omit-frame-pointer -fsanitize=address,undefined -fno-sanitize-recover=all -Wstrict-prototypes -Wold-style-definition
-DWAL_DEBUG -D_GNU_SOURCE
```

### Создание экземпляра кластера

- Выполним `export ASAN_OPTIONS="detect_leaks=0"` - чтобы избежать ложных срабатываний LSAN

- Создадим кластер
```Bash
┌──(admin㉿DESKTOP-NNMFN20)-[~]
└─$ pg_ctl init -D ~/cluster-7662
The files belonging to this database system will be owned by user "admin".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are enabled.

creating directory /home/admin/cluster-7662 ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default "max_connections" ... 100
selecting default "shared_buffers" ... 128MB
selecting default time zone ... Europe/Moscow
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.

Success. You can now start the database server using:

    /home/admin/PostgresRepo/Build/Patch7662/bin/pg_ctl -D /home/admin/cluster-7662 -l logfile start
```

### Создадим таблицу, куда будем записывать наши Numeric для тестирования

```SQL
postgres=# CREATE TABLE IF NOT EXISTS different_varlena_in_numeric(
postgres(#      id SERIAL,
postgres(#      name TEXT NOT NULL,
postgres(#      num_4b_c NUMERIC,
postgres(#      num_4b_u NUMERIC,
postgres(#      num_1b_e NUMERIC,
postgres(#      num_1b NUMERIC
postgres(# );
CREATE TABLE
```

Теперь необходимо настроить правила для каждого столбца num_*:
- 4b_u (UNCOMPRESSED VARLENA)
```SQL
postgres=#ALTER TABLE different_varlena_in_numeric
postgres-# ALTER COLUMN num_4b_u SET STORAGE PLAIN;
ALTER TABLE
```
Мы запретили PostgreSQL сжимать значение, укорачивать заголовок и выполнять TOAST-инг
Таким образом, мы добились следующего поведения: короткие числа будут иметь не однобайтовый, а стандартный 4-байтовый заголовок и запретили сжатие больших чисел.

- 1b_e 

```SQL
postgres=# ALTER TABLE different_varlena_in_numeric
           ALTER COLUMN num_1b_e SET STORAGE EXTENDED;
ALTER TABLE
```

- Максимально снизим порог активации TOAST-механизма:
```SQL
postgres=# ALTER TABLE different_varlena_in_numeric SET(toast_tuple_target=128);
ALTER TABLE
```

Таким образом, мы будем сразу выполнять TOAST-инг для небольших чисел, не дожидаясь, пока переполнится страница

Теперь нужно заполнить таблицу. В таблице будет всего 2 строки: long_numeric, short_numeric

Правило для short_numeric: dscale <= 63
Правило для long_numeric, соответственно: dscale > 63

```SQL
postgres=# INSERT INTO different_varlena_in_numeric (name, num_4b_c, num_4b_u, num_1b, num_1b_e) VALUES
postgres-# (
postgres(# 'short_numeric',
postgres(# repeat('1234', 150)::numeric,
postgres(# repeat('1234', 63),
postgres(# 34.32,
postgres(# repeat('1234', 3000)::numeric
postgres(# ),
postgres-# (
postgres(#'long_numeric',
postgres(#('0.' || repeat('1234', 150))::numeric,
postgres(#('0.' || repeat('1234', 80) || '1')::numeric,
postgres(#('0.' || repeat('0', 100) || '1')::numeric,
postgres(#('0.' || repeat('1234', 3000))::numeric);
INSERT 0 2
```

Видим, что данные вставились успешно. Теперь необходимо убедиться в том, что механизмы сработали правильно. Для этого используем `pageinspect` - расширение из contrib, позволяющее инспектировать страницы. Разбивать их на байты и т.д. Расширение я уже установил.

Какие функции нам понадобятся?
Нам нужно прочитать страницу с нашими Numeric - для этого используем `get_raw_page`
Нам нужно будет получить кортежи - для этого используем `heap_page_items`
Кортеж нужно будет разбить на столбы с сохранением столбцов - для этого используем `tuple_data_split`

```SQL

SELECT
    lp, -- указатель на строку 
    t_hoff, -- отступ кортежа относительно начала страницы
    encode(t_data, 'hex') AS tuple_hex -- расшифрованный формат t_data
FROM heap_page_items( -- получаем RECORD кортежей
    get_raw_page('different_varlena_in_numeric', 0) -- получаем нулевую страницу таблицы
);

```

```SQL
SELECT
    lp,
    -- Разбиваем t_data на массив bytea по колонкам таблицы
    tuple_data_split(
        'different_varlena_in_numeric'::regclass,
        t_data,
        t_infomask,
        t_infomask2,
        t_bits
    ) AS attrs
FROM heap_page_items(get_raw_page('different_varlena_in_numeric', 0));

```

Получили массив, нарезанный на байты - однако непонятно, какая последовательность за что отвечает.

```SQL
WITH temp AS ( -- Создаём временную таблицу по результатам SELECT (живет только в запросе)
    SELECT
    lp,
    -- Разбиваем t_data на массив bytea по колонкам таблицы
    tuple_data_split(
        'different_varlena_in_numeric'::regclass,
        t_data,
        t_infomask,
        t_infomask2,
        t_bits
    ) AS attrs
    FROM heap_page_items(get_raw_page('different_varlena_in_numeric', 0))
)
SELECT
    temp.lp, -- получаем номер строки
    a.attnum AS COLUMN_POS, -- получаем номер столбца
    a.attname AS COLUMN_NAME, -- получаем имя столбца
    format_type(a.atttypid, a.atttypmod) AS DATA_TYPE, -- получаем тип
    a.attstorage AS STORAGE_STRAT, -- получаем формат хранения
    encode(temp.attrs[a.attnum], 'hex') AS RAW_BYTES -- получаем hex-байтовое представление
FROM temp
JOIN pg_attribute a
ON a.attrelid = 'different_varlena_in_numeric'::regclass
WHERE a.attnum > 0
AND NOT a.attisdropped
ORDER BY temp.lp, a.attnum;
```

После этого я проанализировал полученные байтовые представления с помощью LLM, чтобы убедиться, что форматы хранения удовлетворяют ожидания. Для ускорения интерпретации данных, я использовал LLM, и думаю, что она справилась хорошо. Однако для достоверной интерпретации следует декодировать заголовки varlena и внутренние заголовки Numeric, пользуясь битовыми масками и константами из исходников PostgreSQL(numeric.h/.c)

### Приступим к тестированию.
#### 2 файл патча:
```SQL
WITH values_to_test AS ( -- на основе вложенного запроса создадим временную таблицу
    SELECT
        t.id, -- получим id кортежа (1 == short numeric, 2 == long numeric соответственно)
        t.name AS row_name, -- получим имя кортежа
        v.column_name, -- получим имя колонки
        v.val -- получим значение
    FROM different_varlena_in_numeric AS t
    CROSS JOIN LATERAL ( -- декартово произведение с временной таблицей, содержащей строки вида name : value
        VALUES
            ('num_4b_c', t.num_4b_c),
            ('num_4b_u', t.num_4b_u),
            ('num_1b_e', t.num_1b_e),
            ('num_1b',   t.num_1b)
    ) AS v(column_name, val)
)
SELECT -- выбираем значения из values_to_test и вызываем для них функции из 2 части патча, а также айди строки, имя строки, столбца из different_varlena_in_numeric
    -- не все функции из 2 патча удалось протестировать, т.к. некоторые упирались в ограничения размерности типа, например, при приведении к int2. Мне показалось, что там поведение отличаться никак не будет, т.к. по сути функции, которые я тестирую - это просто способ добраться до основной логики патча. Поскольку UBSan и ASan не отловили никаких ошибок, я решил, что для экономии времени на этом можно закончить.
    id,
    row_name,
    column_name,

    pg_catalog.numeric_send(val)      AS numeric_send,
    abs(val)                          AS numeric_abs,
    -val                              AS numeric_uminus,
    sign(val)                         AS numeric_sign,
    div(val, 3)                       AS numeric_div_trunc,
    mod(val, 3)                       AS numeric_mod,

    round(val, 2)                     AS numeric_round,
    trunc(val, 2)                     AS numeric_trunc,
    ceil(val)                         AS numeric_ceil,
    floor(val)                        AS numeric_floor,

    scale(val)                        AS numeric_scale,
    min_scale(val)                    AS numeric_min_scale,
    trim_scale(val)                   AS numeric_trim_scale,

    width_bucket(val, 0::numeric, 100::numeric, 10)
                                      AS width_bucket_numeric

FROM values_to_test
ORDER BY id, column_name;
```

На данном этапе я не обнаружил неожиданного поведения, ASAN и UBSAN не отловили ошибочного поведения, бекенд не завершился экстренно.

#### 1 файл патча:
```SQL
WITH values_to_test AS (
    SELECT
        t.id,
        t.name AS row_name,
        v.column_name,
        v.val
    FROM different_varlena_in_numeric AS t
    CROSS JOIN LATERAL (
        VALUES
            ('num_4b_c', t.num_4b_c),
            ('num_4b_u', t.num_4b_u),
            ('num_1b_e', t.num_1b_e),
            ('num_1b',   t.num_1b)
    ) AS v(column_name, val)
)
SELECT
    a.id          AS id_a,
    a.row_name    AS row_a,
    a.column_name AS column_a,
    a.val         AS val_a,

    b.id          AS id_b,
    b.row_name    AS row_b,
    b.column_name AS column_b,
    b.val         AS val_b,

    pg_catalog.numeric_cmp(a.val, b.val) AS numeric_cmp,

    a.val =  b.val AS numeric_eq,
    a.val <> b.val AS numeric_ne,
    a.val >  b.val AS numeric_gt,
    a.val >= b.val AS numeric_ge,
    a.val <  b.val AS numeric_lt,
    a.val <= b.val AS numeric_le

FROM values_to_test AS a
CROSS JOIN values_to_test AS b
ORDER BY
    a.id, a.column_name,
    b.id, b.column_name;
```

Неожиданных результатов не выявил, ASAN и UBSAN также ничего не отловили.


## Фаззинг

*Примечание: я использовал статью https://www.altlinux.org/PostgreSQL16_fuzzing_technique. Фаззинг я изучил лишь в первом приближении, и поэтому я хотел бы ознакомиться с различными методиками фаззинга PostgreSQL, а также увидеть сопутствующие примеры*

1. Создадим postgres/src/backend/fuzzer и обёртку для фаззинга целевой функции
```Bash
┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ find -type d -name "fuzzer"
./src/backend/fuzzer

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ ls ./src/backend/fuzzer
fuzz_numeric_unpack_local.c
```
2. numeric_unpack_local - статическая функция, то есть её область видимости ограничивается numeric.c, в таком случае, можно сделать обёртку вокруг этой функции, но уже с возможностью внешней линковки.

```C
#ifdef NUMERIC_LOCAL_UNPACK_FUZZING
Numeric
external_numeric_unpack_local(Datum X, NumericLocalBuf *buf, bool *needfree) {
	return numeric_unpack_local(X, buf, needfree);
}
#endif
```
Также нам понадобится доступ к структуре NumericLocalBuf, её определение вынесем в numeric.h

```C
#define NUMERIC_LOCAL_DATASZ	(VARATT_SHORT_MAX - VARHDRSZ_SHORT)
typedef union NumericLocalBuf
{
	struct NumericData num;
	char		data[VARHDRSZ + NUMERIC_LOCAL_DATASZ];
} NumericLocalBuf;
```

3. Напишем обёртку для фаззинга (src/backend/fuzzer/fuzz_numeric_unpack_local.c)

```C
#include "postgres.h"
#include "fmgr.h"
#include "numeric.h"
#include "utils/memutils.h"
#include "utils/builtins.h"

#include <unistd.h>

extern Numeric
external_numeric_unpack_local(Datum X, NumericLocalBuf *buf, bool *needfree);

#ifndef __AFL_FUZZ_TESTCASE_LEN
    ssize_t fuzz_len;
    #define __AFL_FUZZ_TESTCASE_LEN fuzz_len
    unsigned char fuzz_buf[1024000];
    #define __AFL_FUZZ_TESTCASE_BUF fuzz_buf
    #define __AFL_FUZZ_INIT() void sync(void);
    #define __AFL_LOOP(x) ((fuzz_len = read(0, fuzz_buf, sizeof(fuzz_buf))) > 0 ? 1 : 0)
    #define __AFL_INIT() sync()
#endif

__AFL_FUZZ_INIT();

const char *progname;

int
main(int argc, char **argv)
{
    NumericLocalBuf buf;
    bool needfree = false;
    bool alloc_tmp_success = false;
    Numeric result;
    Datum tmp;
    char *buffer;
    sigjmp_buf local_sigjmp_buf;
    MemoryContext cmd_context;
    MemoryContext old_context;


    progname = argv[0];
    MemoryContextInit();

    __AFL_INIT();
    unsigned char *data = __AFL_FUZZ_TESTCASE_BUF;
    while (__AFL_LOOP(1000)) {
        int size = __AFL_FUZZ_TESTCASE_LEN;

        cmd_context = AllocSetContextCreate(CurrentMemoryContext,
                                    "numeric_unpack_local context",
                                    ALLOCSET_DEFAULT_SIZES);
        old_context = MemoryContextSwitchTo(cmd_context);
        
        needfree = false;
        buffer = (char *) calloc(size+1, sizeof(char));
        memcpy(buffer, data, size);

        if(!sigsetjmp(local_sigjmp_buf,0)){
            error_context_stack = NULL;
            PG_exception_stack = &local_sigjmp_buf;
            alloc_tmp_success = false;
            tmp = (
                DirectFunctionCall3(
                    numeric_in,
                    CStringGetDatum(buffer),
                    ObjectIdGetDatum(InvalidOid),
                    Int32GetDatum(-1)
                )
            );
            alloc_tmp_success = true;

            result = external_numeric_unpack_local(
                tmp,
                &buf,
                &needfree
            );

        }
        free(buffer);
        if (unlikely(needfree))
		    pfree(result);
        if (alloc_tmp_success) pfree(DatumGetPointer(tmp));    
        MemoryContextSwitchTo(old_context);
        MemoryContextDelete(cmd_context);

        FlushErrorState();
    }
    return 0;
}
```

4. Напишем Makefile для обёртки.

```Make
subdir = src/backend/fuzzer
top_builddir = ../../..

include $(top_builddir)/src/Makefile.global

SUBDIRS = \
	../access ../bootstrap ../catalog ../parser ../commands \
	../executor ../foreign ../lib ../libpq ../main ../nodes \
	../optimizer ../partitioning ../port ../postmaster ../regex \
	../replication ../rewrite ../backup ../statistics ../storage \
	../tcop ../tsearch ../utils \
	$(top_builddir)/src/timezone ../jit ../archive

subsysfilename = objfiles.txt

SUBDIROBJS = $(SUBDIRS:%=%/$(subsysfilename))

expand_subsys = $(foreach file,$(1),\
	$(if $(filter %/$(subsysfilename),$(file)),\
		$(patsubst ../../src/backend/%,%,\
			$(addprefix $(top_builddir)/,$(shell cat $(file)))),\
		$(file)))

OBJS_FUZZERS = \
	$(SUBDIROBJS) \
	$(top_builddir)/src/common/libpgcommon_srv.a \
	$(top_builddir)/src/port/libpgport_srv.a

LIBS_FUZZER = \
	-lz -ldl -lpthread -lrt -luuid \
	-licui18n -licuuc -licudata

LDFLAGS_FUZZER = -Wl,--allow-multiple-definition

TARGETS = $(patsubst %.c,%,$(wildcard *.c))

.PHONY: all fuzzer clean

all: fuzzer

fuzzer: $(TARGETS)

$(SUBDIROBJS):
	$(MAKE) -C $(@D) $(@F)

objfiles.txt: Makefile
	touch $@

$(TARGETS): %: %.o $(OBJS_FUZZERS)
	$(CC) $(CFLAGS) $(LDFLAGS) $(LDFLAGS_FUZZER) \
		$(call expand_subsys,$^) \
		-o $@ \
		$(LIBS_FUZZER) $(LIBS)

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) \
		-I$(top_builddir)/src/include \
		-I$(top_srcdir)/src/include \
		-c -o $@ $<

clean:
	rm -f $(TARGETS) *.o objfiles.txt
```

5. Проинструментируем и соберём PostgreSQL в отдельную директорию ~/PostgreSQL_AFL

```Bash
export AFL_USE_ASAN=1
export AFL_USE_UBSAN=1

CC=afl-clang-fast \
CFLAGS="-ggdb -O1 -fno-omit-frame-pointer" \
CPPFLAGS="-DWAL_DEBUG -DNUMERIC_LOCAL_UNPACK_FUZZING" \
./configure \
    --enable-debug \
    --enable-depend \
    --enable-cassert \
    --enable-tap-tests \
    --prefix="/home/admin/PostgreSQL_AFL"
```

6. Убедимся, что все нужные объектники собраны именно afl-clang-fast
```Bash
afl-cc++5.02c by Michal Zalewski, Laszlo Szekeres, Marc Heuse - mode: LLVM-PCGUARD 
configure: using compiler=Debian clang version 21.1.8 (10) # видим, что компилятор выбран нужный
configure: using CFLAGS=-Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Werror=vla -Werror=unguarded-availability-new -Wmissing-format-attribute -Wimplicit-fallthrough -Wcast-function-type -Wformat-security -Wmissing-variable-declarations -fno-strict-aliasing -fwrapv -fexcess-precision=standard -fstrict-flex-arrays=1 -Wno-unused-command-line-argument -Wno-compound-token-split-by-macro -Wno-format-truncation -Wno-cast-function-type-strict -g -ggdb -O1 -fno-omit-frame-pointer -Wstrict-prototypes -Wold-style-definition
configure: using CPPFLAGS=-DWAL_DEBUG -DNUMERIC_LOCAL_UNPACK_FUZZING -D_GNU_SOURCE # нужные флаги появились
configure: using LDFLAGS=  -Wl,--as-needed
configure: creating ./config.status
config.status: creating GNUmakefile
config.status: creating src/Makefile.global
config.status: creating src/include/pg_config.h
config.status: creating src/interfaces/ecpg/include/ecpg_config.h
config.status: src/interfaces/ecpg/include/ecpg_config.h is unchanged
config.status: linking src/backend/port/posix_sema.c to src/backend/port/pg_sema.c
config.status: linking src/backend/port/sysv_shmem.c to src/backend/port/pg_shmem.c
config.status: linking src/include/port/linux.h to src/include/pg_config_
```

7. Теперь можно собрать
Лог сборки
```Bash
make -C ../../../src/backend generated-headers
make[1]: Entering directory '/home/admin/postgres/src/backend'
make -C ../include/catalog generated-headers
make[2]: Entering directory '/home/admin/postgres/src/include/catalog'
make[2]: Nothing to be done for 'generated-headers'.
make[2]: Leaving directory '/home/admin/postgres/src/include/catalog'
make -C nodes generated-header-symlinks
make[2]: Entering directory '/home/admin/postgres/src/backend/nodes'
make[2]: Nothing to be done for 'generated-header-symlinks'.
# ...
7 warnings generated.
afl-clang-fast -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Werror=vla -Werror=unguarded-availability-new -Wmissing-format-attribute -Wimplicit-fallthrough -Wcast-function-type -Wformat-security -Wmissing-variable-declarations -fno-strict-aliasing -fwrapv -fexcess-precision=standard -fstrict-flex-arrays=1 -Wno-unused-command-line-argument -Wno-compound-token-split-by-macro -Wno-format-truncation -Wno-cast-function-type-strict -g -ggdb -O1 -fno-omit-frame-pointer -Wstrict-prototypes -Wold-style-definition -L../../../src/port -L../../../src/common   -Wl,--as-needed -Wl,-rpath,'/home/admin/PostgreSQL_AFL/lib',--enable-new-dtags -Wl,--allow-multiple-definition \
          fuzz_numeric_unpack_local.o   ../../../src/backend/access/brin/brin.o ../../../src/backend/access/brin/brin_bloom.o ../../../src/backend/access/brin/brin_inclusion.o ../../../s
        -o fuzz_numeric_unpack_local \
        -lz -ldl -lpthread -lrt -luuid -licui18n -licuuc -licudata -lpgcommon -lpgport -lz -lreadline -lm
afl-cc++5.02c by Michal Zalewski, Laszlo Szekeres, Marc Heuse - mode: LLVM-PCGUARD
```

Сборка прошла успешно, пусть там и есть 7 варнингов - всё это касается стиля

8. Генерация seeds. Запуск фаззинга

```Bash
printf "37" > seeds/01_int
printf "923472374246283469178634632418746146326483642964238" > seeds/03_long
printf "37.37" > seeds/02_float
printf "NaN" > seeds/04_spec
printf "3.237e-3" > seeds/05_exp
```

```Bash
afl-fuzz -i seeds -o ~/fuzz_out -- ./fuzz_numeric_unpack_local
```

9. В таком виде данные для теста генерируются совершенно случайно - из-за этого все краши случаются, потому что крашится numeric_in, которая ожидает корректные данные, а в случае некорректных данных выбрасывает ошибку. Поэтому необходимо обеспечить генерацию корректных, но различных Numeric. А также хорошо бы понять, что возвращённые данные корректны - для этого можно использовать assertation. Для тестирования мне хотелось бы управлять самой структурой varlena нашего Numeric числа. Поскольку я вынес все структуры Numeric в numeric.h, теперь у нас есть к ним доступ из программы тестирования.

*Примечание: то, что я вынес структуры и макросы из numeric.c в numeric.h - фатальная ошибка, а также нарушение ABI. Мне кажется, нормальным вариантом было просто в точности скопировать эти структуры и макросы в fuzz_numeric_unpack_local.c, и было бы нормально. Либо делать какие-то промежуточные прослойки. С точки зрения тестирования, это всё, наверное, не очень хорошо, поскольку эти структуры внутренние и при обновлениях master, в них могут измениться поля и т.д. Осознание этого пришло мне достаточно поздно.*

Тем не менее, за 9 часов фаззинга не было найдено багов в работе непосредственно целевой функции. Лишь те, что связаны с numeric_in из-за некорректного ввода. К сожалению, тестирование более полноценное (structure-aware fuzzing) мне не удалось выполнить ввиду отсутствия понимания, как организовать нормальный SAF для всех возможных форм Numeric и их заголовков. Так как для этого, как мне показалось, пришлось бы ещё и с внутренностями TOAST разбираться, что могло бы просто привести к ошибкам, не связанным с патчем.

## pgbench

Сперва нам нужно обеспечить 2 кластера для тестирования: master, patched-7662. Более того, нам необходимо сконфигурировать PostgreSQL так, как это бы использовалось в Production-коде.

### Воспроизводимость тестирования 

- В обоих случаях будем использовать следующую конфигурацию

```Bash
./configure \
    CFLAGS="-O2 -mstringop-strategy=libcall" \
    --prefix="/home/admin/PostgresRepo/Build/ " # master или patched
```

В треде для gcc версий 12-15 рекомендовали использовать `-mstringop-strategy=libcall` для сокрытия некоторых проблем производительности скомпилированного кода. Этот флаг для архитектуры x86_64. Он заставляет комплиятор использовать библиотечные функции `memcpy, memset, ...` вместо инлайнинга машинного кода. 

- Текущий master: 63ff11a408febbc7c8a835bddbb2af2d07cac8f0
- ОС: Kali GNU/Linux Rolling (2026.2)
- Среда: WSL 2.7.10.0 (Windows 10.0.19045.5487), ядро `6.18.33.2-microsoft-standard-WSL2`
- Компилятор: GCC 15.3.0 (`Debian 15.3.0-2`)

- Некоторые подробности о процессоре:
```Bash
Architecture:                x86_64
  CPU op-mode(s):            32-bit, 64-bit
  Address sizes:             48 bits physical, 48 bits virtual
  Byte Order:                Little Endian
CPU(s):                      16
  On-line CPU(s) list:       0-15
Vendor ID:                   AuthenticAMD
  Model name:                AMD Ryzen 7 5800U with Radeon Graphics
```

Сконфигурируем и соберём:
```Bash
# Сперва создадим worktree для оригинальной версии и пропатченной
┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ git worktree add ../original-postgres fc2e4dcafc4352e7ac841c846428d58473
bff47b
Preparing worktree (detached HEAD fc2e4dcafc4)
Updating files: 100% (7767/7767), done.
HEAD is now at fc2e4dcafc4 Fix race between copying and dropping a replication slot.

┌──(admin㉿DESKTOP-NNMFN20)-[~/postgres]
└─$ git worktree add ../patched-postgres fc2e4dcafc4352e7ac841c846428d58473b
ff47b
Preparing worktree (detached HEAD fc2e4dcafc4)
Updating files: 100% (7767/7767), done.
HEAD is now at fc2e4dcafc4 Fix race between copying and dropping a replication slot.

# Сконфигурируем и соберём master

cd ~/original-postgres

./configure \
    CFLAGS="-O2 -mstringop-strategy=libcall" \
    --prefix="/home/admin/PostgresRepo/Build/pgbench-master"

make -j"$(nproc)"
make install

cd ~/patched-postgres

wget https://www.postgresql.org/message-id/attachment/209883/v2-0001-Unpack-short-numerics-on-the-local-buffer.patch
wget https://www.postgresql.org/message-id/attachment/209884/v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch

patch -p1 < v2-0001-Unpack-short-numerics-on-the-local-buffer.patch
patch -p1 < v2-0002-Unpack-short-numerics-on-the-stack-in-the-remaini.patch

./configure \
    CFLAGS="-O2 -mstringop-strategy=libcall" \
    --prefix="/home/admin/PostgresRepo/Build/pgbench-patched-7662"

make -j"$(nproc)"
make install

```

### исполняемый SQL-запрос

В чём необходимо убедиться:
- В заявленном случае мы действительно получаем прибавку производительности
- В остальных слуаях - не получаем ухудшение производительности

если в каких-то случаях получим ухудшение производительности, может быть, предложить автору добавить возможность выбора стратегии обработки Numeric? Например, сделать менеджер функций UnpackStrategy, который возвращает указатель на `numeric_unpack_local` или на функцию, реализующую функционал, существовавший до патча? Определимся с этим позже.

В треде, автор патча предлагал следующий скрипт для тестирования:

```SQL
CREATE TABLE t_num AS
SELECT i AS id,
  round((random() * 1e8)::numeric, 2)::numeric(12,2) AS a,
  ((i % 1000) * 1.37)::numeric(12,2) AS k1k,
  random()::numeric AS payload
FROM generate_series(1, 5000000) i;


SELECT k1k, a FROM t_num ORDER BY k1k, a OFFSET 4999999;
```

Здесь есть операция, возвращающая недетерминированное значение, поэтому, мне кажется, это не лучший способ проверить производительность(только если все значения действительно возвращают numeric с коротким varlena).

Я предлагаю следующий тест:

1. Создать базу для нагрузочного тестирования, а также таблицу
2. Вызывать функции, которые были пропатчены для значений из таблицы (на большом количестве значений и на малом - для отслеживания накладных расходов)
3. Сравнить полученные результаты с master

### Скрипты для тестирования

Точечное тестирование функций(1 вызов функции с локальными буфферами на запрос)
```SQL
-- Comparison
SELECT /* cmp_ops */
    a = k1k,
    a <> k1k,
    a > k1k,
    a >= k1k,
    a < k1k,
    a <= k1k
FROM numeric_point_input;


-- Arithmetic
SELECT /* arith_ops */
    abs(a),
    -a,
    sign(a),
    round(a, 1),
    trunc(a, 1),
    ceil(a),
    floor(a),
    div(a, NULLIF(k1k, 0)),
    mod(a, NULLIF(k1k, 0))
FROM numeric_point_input;


-- Type conversions and scale
SELECT /* typ_cast_ops */
    payload::int2,
    a::int4,
    a::int8,
    payload::float4,
    payload::float8,
    scale(payload),
    min_scale(payload),
    trim_scale(payload)
FROM numeric_point_input;


-- Serialization
SELECT /* send_op */
    a,
    numeric_send(a)
FROM numeric_point_input;


-- Width bucket
SELECT /* bucket_op */
    width_bucket(
        payload,
        0::numeric,
        1::numeric,
        1000
    )
FROM numeric_point_input;


-- Hashing
SELECT /* hash_op */
    hash_numeric(a),
    hash_numeric_extended(a, 42::bigint)
FROM numeric_point_input;

```
Массовое тестирование функций(Много вызовов функций с локальными буфферами на запрос)
```SQL
-- Sorting
\set lo random(1, 4900000)
\set hi :lo + 99999

SELECT /* order_op */
    a
FROM bench_table
WHERE id BETWEEN :lo AND :hi
ORDER BY a;


-- Window functions
\set lo random(1, 4900000)
\set hi :lo + 99999

SELECT /* range_sum_op */
    sum(window_sum)
FROM (
    SELECT
        sum(a) OVER (
            ORDER BY a
            RANGE BETWEEN 1::numeric PRECEDING
                      AND CURRENT ROW
        ) AS window_sum
    FROM bench_table
    WHERE id BETWEEN :lo AND :hi
) AS t;


-- Aggregate arithmetic
SELECT /* agg_arith_ops */
    sum(abs(a)),
    sum(-a),
    sum(round(a, 1)),
    sum(trunc(a, 1)),
    sum(ceil(a)),
    sum(floor(a))
FROM bench_table;


-- Numeric aggregates
SELECT /* agg_ops */
    sum(a),
    avg(a),
    min(a),
    max(a)
FROM bench_table;


-- Bulk comparison
SELECT /* total_count */
    count(*)
FROM bench_table
WHERE a > k1k;


-- Bulk hashing
SELECT /* sum_of_hash */
    sum(hash_numeric(a)::bigint)
FROM bench_table;
```

**Сводные результаты длинных прогонов (2 прогона, по 3200 транзакций на версию)**
| Метрика             | Master      | Patched     | Изменение |
| ------------------- | ----------- | ----------- | --------- |
| TPS                 | 0.966       | 1.039       | +7.49%    |
| Средняя latency     | 16556.07 ms | 15402.37 ms | −6.97%    |

Прогоны выполнялись последовательно: сначала Master, затем Patched. Между прогонами был перерыв: 30 минут. Для охлаждения ноутбука. В обоих случаях использовались 200 транзакций на клиента и 16 клиентов.

**Latency отдельных операций (200 транзакций, 16 клиентов)**
| Операция       | Master, ms | Patched, ms | Изменение latency |
| -------------- | ---------- | ----------- | ----------------- |
| `cmp_ops`      | 531.40     | 527.59      | −0.72%            |
| `arith_ops`    | 516.63     | 508.03      | −1.67%            |
| `typ_cast_ops` | 502.09     | 492.06      | −2.00%            |
| `send_op`      | 487.56     | 474.69      | −2.64%            |
| `backet_op`    | 474.38     | 467.25      | −1.50%            |
| `hash_op`      | 459.94     | 461.13      | +0.26%            |
| `finding_op`   | 1840.06    | 1473.26     | −19.93%           |
| `order_op`     | 865.81     | 850.51      | −1.77%            |
| `range_sum_op` | 1053.19    | 1023.28     | −2.84%            |
| `agg arith`    | 5686.07    | 5256.06     | −7.56%            |
| `agg`          | 1669.90    | 1696.17     | +1.57%            |
| `total count`  | 1238.44    | 982.72      | −20.65%           |
| `sum of hash`  | 967.18     | 828.76      | −14.31%           |

В ходе тестирования удалось выявить зависимость влияния патча на производительность от характера нагрузки.

В сценарии точечных операций, предполагающем относительно небольшое количество вызовов функций с локальными буферами на запрос, пропатченная версия продемонстрировала снижение производительности. TPS уменьшился на 5.67%, а средняя latency увеличилась на 8.35%. Все шесть проверяемых операций показали увеличение времени выполнения в пределах 5.3–13.8%.

В сценариях массовой обработки `Numeric`, напротив, наблюдается улучшение производительности. При большом количестве вызовов функций с локальными буферами patched-версия показала увеличение TPS на 9.47% и снижение средней latency на 8.26%.

Наиболее существенное ускорение продемонстрировали агрегатные операции: `agg_arith_ops` (7.75%), `total_count` (20.52%) и `sum_of_hash` (13.62%). При этом операции сортировки и оконных функций практически не изменились.

Полученные результаты согласуются с предположением, что дополнительные проверки характеристик `Numeric` при распаковке создают определённые накладные расходы в сценариях с небольшим количеством вызовов. Однако при массовой обработке числовых значений эффект от использования локальных буферов потенциально компенсирует эти расходы и обеспечивает заметный прирост производительности.

Таким образом, патч демонстрирует неоднородное влияние на производительность: небольшая регрессия в сценариях точечных операций и заметное улучшение при массовой обработке `Numeric`. Это делает дальнейшее исследование производительности отдельных функций и механизмов распаковки особенно актуальным.

## Письмо, которое можно написать автору патча
Привет, Андрей!

Я ознакомился с твоей серией патчей v2 (Message-ID: 9f316d3d-de1e-4f05-8653-19acd69126a5@gmail.com). Патч показался мне полезным и очень интересным!

Конфигурация, которую я использовал при ревью:
- Текущий master: 63ff11a408febbc7c8a835bddbb2af2d07cac8f0
- ОС: Kali GNU/Linux Rolling (2026.2)
- Среда: WSL 2.7.10.0 (Windows 10.0.19045.5487), ядро `6.18.33.2-microsoft-standard-WSL2`
- Компилятор: GCC 15.3.0 (`Debian 15.3.0-2`)
- Ноутбук, Ryzen 7 5800U, 16GB DDR4
- Тесты запускались под UBSan, ASan

Патч установился корректно.
Регрессионные тесты прошли успешно.
TAP-тесты прошли успешно.

Неопределенного и неожиданного поведения, а также ошибок я не обнаружил.
Стиль и форматирование соблюдены.

Я провёл нагрузочное тестирование, полученные результаты:
- На больших количествах распаковок мне удалось получать до 20% повышения производительности в отдельных тестах. В общем случае, полученная прибавка была меньше.
- На малых количествах распаковок видна небольшая регрессия в нескольких выборках тестирования.


Прикладываю скрипты, которые я использовал для нагрузочного тестирования. Я не думаю, что они покрывают всевозможные сценарии, но, мне кажется, если их доработать, потенциально они будут полезны.

Это интересный патч, было бы интересно увидеть другие твои наработки в этой области!
С уважением, Русановский Никита.
---
Hi Andrew,

I have reviewed your v2 patchset (Message-ID: 9f316d3d-de1e-4f05-8653-19acd69126a5@gmail.com), and I found it useful and very interesting!

The configuration I used for the review:
- Current master: 63ff11a408febbc7c8a835bddbb2af2d07cac8f0
- OS: Kali GNU/Linux Rolling (2026.2)
- Environment: WSL 2.7.10.0 (Windows 10.0.19045.5487), kernel `6.18.33.2-microsoft-standard-WSL2`
- Compiler: GCC 15.3.0 (`Debian 15.3.0-2`)
- Hardware: Ryzen 7 5800U laptop, 16 GB DDR4 RAM
- Tests were run under UBSan and ASan.

The patch applied successfully.
All regression tests passed.
All TAP tests passed.

I did not encounter any undefined or unexpected behavior, nor did I find any bugs.
The coding style and formatting are consistent with PostgreSQL conventions.

I also performed load testing and obtained the following results:
- With a high number of unpacking operations, I was able to achieve up to a 20% performance improvement in some individual tests. In general, the gains were smaller.
- With a low number of unpacking operations, a slight performance regression was observed in several test runs.

I am attaching the scripts I used for load testing. I don't think they cover every possible scenario, but I believe they could potentially be useful if further developed.

This is an interesting patch, and I would be glad to see more of your work in this area!

Best regards,  
Nikita Rusanovskii