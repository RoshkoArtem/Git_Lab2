Лабораторна робота 2: Робота з гілками (Branching) в Git
Студент: Рошко Артем
Група: 42 КН

Мета роботи:
Ознайомитися з роботою з гілками в системі контролю версій Git:
- створення та перемикання між гілками;
- внесення змін у різних гілках;
- злиття гілок (merge) без конфліктів;
- створення та вирішення конфліктів під час злиття;
- перегляд історії комітів з урахуванням гілок.

Робочий каталог:
C:\Users\User\Projects\GitR_A\L2

----------------------------------------------------------------------
1. Ініціалізація репозиторію та перший коміт на гілці master
----------------------------------------------------------------------

Перехід у каталог L2 та ініціалізація нового репозиторію:

git init

Результат:
Initialized empty Git repository in C:/Users/User/Projects/GitR_A/L2/.git/

Перевірка стану:

git status

Результат:
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)

Створення вихідного файлу branch.txt:

echo "Початковий текст для лабораторної роботи 2 (гілки)." > branch.txt

Перегляд вмісту файлу:

type branch.txt

Результат:
Початковий текст для лабораторної роботи 2 (гілки).

Додавання файлу до індексу (staging area):

git add branch.txt

Створення першого коміту:

git commit -m "Initial commit with branch.txt for lab2"

Результат:
[master (root-commit) 7b51e70] Initial commit with branch.txt for lab2
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 branch.txt

Перевірка стану:

git status

Результат:
On branch master
nothing to commit, working tree clean

Перегляд історії комітів (скорочений формат):

git log --oneline

Результат:
7b51e70 (HEAD -> master) Initial commit with branch.txt for lab2

----------------------------------------------------------------------
2. Створення гілки feature-branch і робота в ній
----------------------------------------------------------------------

Створення нової гілки feature-branch і перемикання на неї:

git checkout -b feature-branch

Результат:
Switched to a new branch 'feature-branch'

Перегляд списку гілок:

git branch

Результат:
* feature-branch
  master

Редагування файлу branch.txt в гілці feature-branch:

echo "Текст з гілки feature-branch (лаба 2)." > branch.txt

Перегляд вмісту:

type branch.txt

Результат:
Текст з гілки feature-branch (лаба 2).

Додавання зміненого файлу до індексу:

git add branch.txt

Коміт змін у гілці feature-branch:

git commit -m "Update branch.txt in feature-branch"

Результат:
[feature-branch 201d01c] Update branch.txt in feature-branch
 1 file changed, 0 insertions(+), 0 deletions(-)

----------------------------------------------------------------------
3. Злиття гілки feature-branch у master (без конфліктів)
----------------------------------------------------------------------

Перехід назад на гілку master:

git checkout master

Результат:
Switched to branch 'master'

Перегляд поточного вмісту branch.txt на master:

type branch.txt

Результат:
Початковий текст для лабораторної роботи 2 (гілки).

Злиття гілки feature-branch у master:

git merge feature-branch

Результат (fast-forward merge):
Updating 7b51e70..201d01c
Fast-forward
 branch.txt | Bin 108 -> 82 bytes
 1 file changed, 0 insertions(+), 0 deletions(-)

Перевірка стану:

git status

Результат:
On branch master
nothing to commit, working tree clean

Перегляд історії з графом:

git log --oneline --graph --all

Результат:
* 201d01c (HEAD -> master, feature-branch) Update branch.txt in feature-branch
* 7b51e70 Initial commit with branch.txt for lab2

----------------------------------------------------------------------
4. Створення ситуації з конфліктом під час злиття
----------------------------------------------------------------------

4.1. Зміни у файлі branch.txt в гілці feature-branch

Перехід на гілку feature-branch:

git checkout feature-branch

Результат:
Switched to branch 'feature-branch'

Редагування файлу:

echo "Версія файлу з гілки feature-branch (конфлікт)." > branch.txt

Коміт змін:

git commit -am "Change branch.txt in feature-branch (for conflict)"

Результат:
[feature-branch 2cbcf46] Change branch.txt in feature-branch (for conflict)
 1 file changed, 0 insertions(+), 0 deletions(-)

4.2. Зміни у файлі branch.txt в гілці master

Перехід на master:

git checkout master

Результат:
Switched to branch 'master'

Редагування файлу:

echo "Версія файлу з гілки master (конфлікт)." > branch.txt

Коміт змін:

git commit -am "Change branch.txt in master (for conflict)"

Результат:
[master 575e53d] Change branch.txt in master (for conflict)
 1 file changed, 0 insertions(+), 0 deletions(-)

Тепер один і той самий файл branch.txt має різний вміст у двох гілках, що призведе до конфлікту при злитті.

----------------------------------------------------------------------
5. Злиття з конфліктом та його вирішення
----------------------------------------------------------------------

Спроба злиття feature-branch у master:

git merge feature-branch

Результат:
warning: Cannot merge binary files: branch.txt (HEAD vs. feature-branch)
Auto-merging branch.txt
CONFLICT (content): Merge conflict in branch.txt
Automatic merge failed; fix conflicts and then commit the result.

Git повідомляє, що автоматичне злиття не вдалося через конфлікт у файлі branch.txt.

Відкриття файлу для редагування в редакторі:

code branch.txt

(У файлі були наявні конфліктні блоки з мітками <<<<<<<, =======, >>>>>>>. Після ручного редагування було обрано фінальний вміст.)

Додавання виправленого файлу до індексу:

git add branch.txt

Створення коміту з описом вирішення конфлікту:

git commit -m "Resolve merge conflict between master and feature-branch in branch.txt"

Результат:
[master f4b7a68] Resolve merge conflict between master and feature-branch in branch.txt

Повторна перевірка стану:

git status

Результат:
On branch master
nothing to commit, working tree clean

Перегляд графа історії:

git log --oneline --graph --all

Результат:
*   f4b7a68 Resolve merge conflict between master and feature-branch in branch.txt
|\
| * 2cbcf46 (feature-branch) Change branch.txt in feature-branch (for conflict)
* | 575e53d Change branch.txt in master (for conflict)
|/
* 201d01c Update branch.txt in feature-branch
* 7b51e70 Initial commit with branch.txt for lab2

Далі було ще раз оновлено фінальний вміст файлу branch.txt (об’єднаний текст) і закомічено:

type branch.txt
Версія файлу з гілки master (конфлікт).

git add branch.txt
git commit -m "Resolve merge conflict between master and feature-branch in branch.txt"

Результат:
[master 580392b] Resolve merge conflict between master and feature-branch in branch.txt
 1 file changed, 0 insertions(+), 0 deletions(-)

Перевірка історії:

git log --oneline --graph --all

Результат:
* 580392b (HEAD -> master) Resolve merge conflict between master and feature-branch in branch.txt
*   f4b7a68 Resolve merge conflict between master and feature-branch in branch.txt
|\
| * 2cbcf46 (feature-branch) Change branch.txt in feature-branch (for conflict)
* | 575e53d Change branch.txt in master (for conflict)
|/
* 201d01c Update branch.txt in feature-branch
* 7b51e70 Initial commit with branch.txt for lab2

Перегляд фінального вмісту файлу branch.txt:

type branch.txt

Результат:
Об’єднана версія файлу з гілок master та feature-branch (лаба 2).

----------------------------------------------------------------------
6. Основні команди Git, використані в роботі
----------------------------------------------------------------------

git init
    Ініціалізація нового локального репозиторію в поточній директорії.

git status
    Перегляд поточного стану репозиторію (гілка, змінені файли, індекс).

git add <файл>
    Додавання файлу до індексу (staging area) перед створенням коміту.

git commit -m "повідомлення"
git commit -am "повідомлення"
    Фіксація змін у репозиторії. Опція -a дозволяє автоматично додати всі відслідковувані змінені файли.

git branch
    Перегляд списку гілок у репозиторії.

git checkout -b feature-branch
    Створення нової гілки feature-branch і перемикання на неї.

git checkout master
    Перемикання на гілку master.

git merge <гілка>
    Злиття вказаної гілки в поточну. При відсутності конфліктів може виконуватись fast-forward merge.

git log --oneline --graph --all
    Перегляд історії комітів у компактному форматі з відображенням графу гілок.

----------------------------------------------------------------------
7. Висновки
----------------------------------------------------------------------

У ході виконання лабораторної роботи №2 було:

- створено новий Git-репозиторій у каталозі L2;
- додано вихідний файл branch.txt та зроблено початковий коміт на гілці master;
- створено окрему гілку feature-branch, у якій були внесені зміни та зафіксований коміт;
- виконано злиття гілки feature-branch у master без конфліктів (fast-forward merge);
- змодельовано ситуацію з конфліктом, змінивши один і той самий файл у двох гілках;
- при злитті отримано конфлікт, який було вручну виправлено, після чого створено коміт(и) з описом вирішення конфлікту;
- за допомогою git log --oneline --graph --all проаналізовано історію гілок і комітів.

Отримані навички демонструють базову, але дуже важливу практику роботи з гілками в Git, яка використовується в реальних проєктах під час розробки нових функцій, виправлення помилок та підготовки релізів.
