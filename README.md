# assembler

пример , как должен быть 

assembler/
  ├── index.html # Главная страница (оглавление вашего конспекта)
  ├── css/
    │└── style.css                            # Общие стили для всех страниц
  ├── lessons/                               # HTML-страницы с теорией и разбором кода
  │ ├── 01-registers.html                    # Урок 1: Регистры процессора (RAX, RBX, RCX...)
  │ ├── 02-syscalls.html                     # Урок 2: Системные вызовы в Linux (Hello World)
  │ └── 03-math-and-jumps.html               # Урок 3: Арифметика и переходы (jmp, cmp)
  └── code/                                   # Рабочие примеры кода на ассемблере
    ├── 01_hello/
      │ └── hello.asm
    └── 02_add_numbers/
      └── add.asm
