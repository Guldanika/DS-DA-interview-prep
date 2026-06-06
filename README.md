# DS-DA-interview-prep



1. **Преждевременная оценка сложности:** Сначала мы озвучиваем асимптотику ($O(N)$, $O(\log N)$) по времени и памяти, а только потом пишем код.
2. **Edge Cases (Краевые условия):** Пустые структуры, переполнения, дубликаты.
3. **Trade-offs (Компромиссы):** Мы всегда сопоставляем экономию памяти с выигрышем по времени.

Поехали. Разберем все 11 задач на максималках. В качестве языка я выберу **Python**, так как он позволяет сфокусироваться на чистой логике алгоритма, не перегружая рекрутера синтаксическим шумом.

---

## 1. Two Sum

### Pitch рекрутеру:

> «Брутфорс-решение через вложенные циклы занимает $O(N^2)$ времени. Чтобы оптимизировать это до линейного времени $O(N)$, мы применим компромисс (Time-Space Trade-off) и пожертвуем $O(N)$ памяти, создав хэш-таблицу. Мы будем идти по массиву в один проход, проверяя, видели ли мы уже «дополнение» (target - current_value). Если да — мы нашли пару».

### Сложность:

* **Time:** $O(N)$ — один проход по массиву. Поиск в хэш-таблице занимает $O(1)$ в среднем.
* **Space:** $O(N)$ — в худшем случае сохраним все элементы в `hash_map`.

### Реализация:

```python
def twoSum(nums: list[int], target: int) -> list[int]:
    seen = {}  # value -> index
    for index, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], index]
        seen[num] = index
    return []  # Гарантируется, что решение есть, но для сейфти

```

---

## 2. Merge Intervals

### Pitch рекрутеру:

> «Ключевой инсайт здесь: если мы отсортируем интервалы по их времени начала, то все перекрывающиеся интервалы окажутся соседними. Это позволяет нам применить жадный (Greedy) подход. Мы берем первый интервал и итерируемся по остальным. Если текущий интервал начинается до того, как закончился предыдущий, мы их сливаем (обновляя конец на максимум из двух)».

### Сложность:

* **Time:** $O(N \log N)$ — доминирует сортировка массива. Сам проход по массиву занимает линейное время $O(N)$.
* **Space:** $O(N)$ или $O(\log N)$ в зависимости от реализации алгоритма сортировки (Timsort в Python использует выделенную память).

### Реализация:

```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    if not intervals:
        return []
        
    # Сортируем по координате старта
    intervals.sort(key=lambda x: x[0])
    
    merged = [intervals[0]]
    for current in intervals[1:]:
        prev_start, prev_end = merged[-1]
        curr_start, curr_end = current
        
        if curr_start <= prev_end:
            # Наложение обнаружено, расширяем конец предыдущего интервала
            merged[-1][1] = max(prev_end, curr_end)
        else:
            # Наложения нет, добавляем новый интервал в результат
            merged.append(current)
            
    return merged

```

---

## 3. Find First and Last Position of Element

### Pitch рекрутеру:

> «Массив уже отсортирован, а требование по времени $O(\log N)$ явно указывает на необходимость бинарного поиска. Стандартный бинарный поиск найдет любой дубликат элемента. Модифицируем его: сделаем две функции. Первая при нахождении элемента продолжит искать *левее* (чтобы найти первую позицию), а вторая — *правее* (чтобы найти последнюю)».

### Сложность:

* **Time:** $O(\log N)$ — два последовательных бинарных поиска.
* **Space:** $O(1)$ — поиск выполняется in-place.

### Реализация:

```python
def searchRange(nums: list[int], target: int) -> list[int]:
    def find_bound(is_first: bool) -> int:
        left, right = 0, len(nums) - 1
        bound = -1
        while left <= right:
            mid = left + (right - left) // 2  # Защита от переполнения инта
            if nums[mid] == target:
                bound = mid
                if is_first:
                    right = mid - 1  # Продолжаем искать левее
                else:
                    left = mid + 1   # Продолжаем искать правее
            elif nums[mid] < target:
                left = mid + 1
            else:
                right = mid - 1
        return bound

    return [find_bound(True), find_bound(False)]

```

---

## 4. Detect Cycle in a Linked List (Floyd’s Tortoise and Hare)

### Pitch рекрутеру:

> «Хранение посещенных нод в хэш-сете требует $O(N)$ памяти, что неэффективно. Применим алгоритм Флойда (двух указателей: "черепахи" и "зайца"). Медленный указатель делает один шаг за итерацию, быстрый — два. Если в списке есть цикл, быстрый указатель неизбежно догонит медленный (зайдет ему в хвост) внутри цикла, подобно болидам на гоночном треке».

### Сложность:

* **Time:** $O(N)$ — если цикла нет, быстрый дойдет до конца за $N/2$ шагов. Если цикл есть, они встретятся за линейное время.
* **Space:** $O(1)$ — используются только две ссылки.

### Реализация:

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def hasCycle(head: ListNode) -> bool:
    if not head or not head.next:
        return False
        
    slow = head
    fast = head
    
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        
        if slow == fast:
            return True  # Цикл обнаружен
            
    return False

```

---

## 5. LRU Cache (Least Recently Used)

### Pitch рекрутеру:

> «Чтобы операции `get` и `put` работали за $O(1)$, нам нужно объединить две структуры данных. **HashMap** обеспечивает мгновенный поиск ноды по ключу за $O(1)$. **Двусвязный список (Doubly Linked List)** позволяет нам переставлять элементы (обновлять актуальность) и удалять самый старый элемент из конца структуры за постоянное время $O(1)$ без необходимости сдвигать другие элементы, как в массиве».

### Сложность:

* **Time:** $O(1)$ для `get` и `put`.
* **Space:** $O(Capacity)$ — храним не более заданного количества элементов в кэше.

### Реализация:

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> Node
        # Фиктивные ноды (Dummies) для упрощения логики крайних точек списка
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node):
        """Удаление ноды из списка."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_head(self, node: Node):
        """Вставка новой ноды сразу после head (самая свежая)."""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key in self.cache:
            node = self.cache[key]
            self._remove(node)
            self._add_to_head(node)  # Делаем ноду самой свежей
            return node.val
        return -1

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
            
        new_node = Node(key, value)
        self._add_to_head(new_node)
        self.cache[key] = new_node
        
        if len(self.cache) > self.capacity:
            # Удаляем наименее используемый элемент (перед tail)
            lru_node = self.tail.prev
            self._remove(lru_node)
            del self.cache[lru_node.key]

```

---

## 6. Subsets (Power Set)

### Pitch рекрутеру:

> «Генерация всех подмножеств — это классическая задача на бэктрекинг (поиск с возвратом). Множество всех подмножеств содержит $2^N$ элементов. Мы строим дерево решений: на каждом шагу у нас есть выбор — либо включить текущий элемент в подмножество, либо пропустить его, после чего мы рекурсивно переходим к следующему элементу».

### Сложность:

* **Time:** $O(N \cdot 2^N)$ — всего $2^N$ подмножеств, и на копирование каждого уходит $O(N)$ времени.
* **Space:** $O(N)$ — глубина стека рекурсии ограничена размером входного массива.

### Реализация:

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(start: int, current_subset: list[int]):
        # Каждое состояние пути является валидным подмножеством
        result.append(list(current_subset))
        
        for i in range(start, len(nums)):
            current_subset.append(nums[i])      # Выбор элемента
            backtrack(i + 1, current_subset)   # Рекурсивный спуск
            current_subset.pop()               # Бэктрек (отмена выбора)

    backtrack(0, [])
    return result

```

---

## 7. Kth Largest Element in an Array

### Pitch рекрутеру:

> «Сортировка всего массива заняла бы $O(N \log N)$. Мы можем лучше. Используя структуру данных **Мин-Куча (Min-Heap)** размером $K$, мы можем удерживать внутри только $K$ самых больших элементов, встреченных на данный момент. Если куча переполняется, мы выталкиваем самый маленький элемент (`heappop`). В конце на вершине кучи окажется $K$-й по величине элемент».
> *(Примечание для топ-инженеров: Алгоритм Quickselect дает $O(N)$ в среднем, но $O(N^2)$ в худшем случае. Куча дает стабильные $O(N \log K)$, что на практике предпочтительнее для распределенных систем благодаря детерминированности по памяти).*

### Сложность:

* **Time:** $O(N \log K)$ — проход по массиву ($N$ шагов), внутри каждого операция вставки в кучу занимает $\log K$.
* **Space:** $O(K)$ — память для хранения элементов внутри кучи.

### Реализация:

```python
import heapq

def findKthLargest(nums: list[int], k: int) -> int:
    min_heap = []
    for num in nums:
        heapq.heappush(min_heap, num)
        if len(min_heap) > k:
            heapq.heappop(min_heap)
            
    return min_heap[0]  # Корень мин-кучи содержит k-й наибольший элемент

```

---

## 8. Longest Palindromic Substring

### Pitch рекрутеру:

> «Очевидное решение через динамическое программирование требует матрицы $O(N^2)$ по памяти. Оптимизируем это, убрав пространственную сложность. Мы применим метод **«Расширения из центра» (Expand Around Center)**. Любой палиндром симметричен. Центров у нас может быть $2N - 1$ (нода как центр для нечетных палиндромов вроде "aba", или промежуток между нодами для четных вроде "abba"). Мы просто "шагаем" указателями влево и вправо из каждого центра, пока сохраняется свойство палиндрома».

### Сложность:

* **Time:** $O(N^2)$ — в худшем случае (например, строка из одинаковых букв "aaaa") мы будем полностью расширяться для каждого центра.
* **Space:** $O(1)$ — мы храним только индексы начала и конца самой длинной подстроки.

### Реализация:

```python
def longestPalindrome(s: str) -> str:
    if not s:
        return ""
        
    start, end = 0, 0
    
    def expand_around_center(left: int, right: int) -> int:
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return right - left - 1  # Возвращает длину найденного палиндрома

    for i in range(len(s)):
        len1 = expand_around_center(i, i)      # Нечетные палиндромы, например "aba"
        len2 = expand_around_center(i, i + 1)  # Четные палиндромы, например "abba"
        max_len = max(len1, len2)
        
        if max_len > (end - start):
            # Пересчитываем границы максимального палиндрома
            start = i - (max_len - 1) // 2
            end = i + max_len // 2
            
    return s[start:end + 1]

```

---

## 9. Word Break

### Pitch рекрутеру:

> «Решим задачу с помощью одномерного Динамического Программирования (Bottom-Up DP). Мы создадим массив `dp` длины $N+1$, где `dp[i]` будет означать, можно ли составить префикс строки `s` длины `i` из слов в словаре. Для вычисления `dp[i]` мы смотрим назад на все возможные валидные префиксы `j < i`. Если `dp[j] == True` и оставшийся кусок `s[j:i]` есть в словаре (который мы приведем к типу хэш-сета для поиска за $O(1)$) — то `dp[i] = True`».

### Сложность:

* **Time:** $O(N^3)$ — два вложенных цикла ($N^2$) + операция взятия подстроки (слайсинг) в Python, которая занимает до $O(N)$ времени. Оптимизировать это можно с помощью структуры данных **Trie (Префиксное дерево)**, убрав накладные расходы на слайсинг.
* **Space:** $O(N + M)$ — где $N$ это размер массива `dp`, а $M$ — память под хэш-сет словаря.

### Реализация:

```python
def wordBreak(s: str, wordDict: list[str]) -> bool:
    word_set = set(wordDict)  # Переводим в O(1) поиск
    dp = [False] * (len(s) + 1)
    dp[0] = True  # Пустая строка — всегда True базис
    
    for i in range(1, len(s) + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break  # Если нашли хотя бы одно разбиение для префикса i, выходим
                
    return dp[len(s)]

```

---

## 10. Dijkstra’s Algorithm

### Pitch рекрутеру:

> «Дейкстра находит кратчайший путь от одной вершины графа до всех остальных во взвешенном графе с неотрицательными весами ребер. Жадный выбор следующей вершины с наименьшим текущим расстоянием неэффективен перебором за $O(V)$. Используем **Мин-Кучу (Priority Queue)**. Мы извлекаем вершину с минимальным весом, проводим релаксацию всех её соседей и пушим обновленные веса обратно в кучу».

### Сложность:

* **Time:** $O((V + E) \log V)$ — каждая вершина извлекается из кучи один раз, и каждая релаксация ребра обновляет приоритет в куче.
* **Space:** $O(V + E)$ — для хранения графа (список смежности) и кучи.

### Реализация:

```python
import heapq

def dijkstra(graph: dict, start: int) -> dict:
    # graph: { node: [(neighbor, weight), ...] }
    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    
    # Элемент кучи: (distance, node)
    priority_queue = [(0, start)]
    
    while priority_queue:
        current_distance, current_node = heapq.heappop(priority_queue)
        
        # Важно: если мы уже нашли путь короче, игнорируем устаревшую запись в куче
        if current_distance > distances[current_node]:
            continue
            
        for neighbor, weight in graph[current_node]:
            distance = current_distance + weight
            
            # Если нашли путь короче — релаксируем ребро
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(priority_queue, (distance, neighbor))
                
    return distances

```

---

## 11. Hamiltonian Path (Advanced)

### Pitch рекрутеру:

> «Поиск Гамильтонова пути (пути, посещающего каждую вершину ровно один раз) — это известная **NP-полная** задача. Брутфорс через перебор всех перестановок займет катастрофические $O(V!)$. Мы можем применить **Динамическое программирование с битовыми масками (Bitmask DP)**. Битовая маска будет представлять подмножество посещенных вершин (где $i$-й бит равен 1, если вершина $i$ посещена). Состояние DP определяется как `dp(mask, u)`: можно ли посетить вершины из `mask`, закончив путь в вершине `u`».

### Сложность:

* **Time:** $O(V^2 \cdot 2^V)$ — всего у нас $V \cdot 2^V$ состояний, и для каждого состояния мы перебираем до $V$ переходов к соседним вершинам. Это намного быстрее факториала для графов со средним числом вершин (до 20-22).
* **Space:** $O(V \cdot 2^V)$ — размер таблицы мемоизации.

### Реализация:

```python
def hasHamiltonianPath(graph: list[list[int]], num_nodes: int) -> bool:
    # graph представлен в виде матрицы смежности: graph[u][v] == 1, если есть ребро
    
    # Таблица мемоизации: (mask, current_node) -> bool
    memo = {}
    
    def dp(mask: int, u: int) -> bool:
        # Базовый случай: если все биты выставлены в 1, мы посетили все вершины
        if mask == (1 << num_nodes) - 1:
            return True
            
        if (mask, u) in memo:
            return memo[(mask, u)]
            
        for v in range(num_nodes):
            # Если между u и v есть ребро и v еще не посещена
            if graph[u][v] == 1 and not (mask & (1 << v)):
                if dp(mask | (1 << v), v):
                    memo[(mask, u)] = True
                    return True
                    
        memo[(mask, u)] = False
        return False

    # Гамильтонов путь может начинаться с ЛЮБОЙ вершины графа
    for start_node in range(num_nodes):
        if dp(1 << start_node, start_node):
            return True
            
    return False

```

---

### Заключение для собеседования в Google:

На реальном интервью, написав этот код, не забудь сразу предложить **Тест-кейсы**:

1. *«Давайте проверим пустой инпут...»*
2. *«Что будет, если в массиве будут отрицательные числа?»* (Критично для задачи 7 и 10).
3. *«В реальном продакшене я бы вынес константы в конфигурационный файл и добавил логирование ошибок сборки мусора в LRU-кэше...» 
