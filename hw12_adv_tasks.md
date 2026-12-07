# Задача 1
## Класс
```
using System;
namespace homework
{
    public class List<T>
    {
        private T[] _buffer;
        private int _size;
        private int _capacity;

        public int Size { get => _size; }
        public int Capacity
        {
            get => _capacity;
            set
            {
                if (value < 1)
                {
                    throw new ArgumentException("Вместимость не может быть меньше 1");
                }
                else if (value < _size)
                {
                    _size = value;
                }
                
                T[] newBuffer = new T[value];
    
                if (_buffer != null)
                {
                    for (int i = 0; i < _size; i++)
                    {
                        newBuffer[i] = _buffer[i];
                    }                  
                }
                _buffer = newBuffer;
                _capacity = value;
            }
        }

        public List()
        {
            Capacity = 4;
        }
        public List(int capacity)
        {
            Capacity = capacity;
        }
        public List(int count, T defaultValue)
        {
            if (count < 0) throw new ArgumentException("Количество помещаемых значений не может быть отрицательным");
            Capacity = count == 0? 4: count;
            _size = count;
            _buffer = new T[_capacity];

            for (int i = 0; i < count; i++)
            {
                _buffer[i] = defaultValue;
            }
        }

        public T this[int index]
        {
            get
            {
                if (index < 0 || index >= _size) throw new ArgumentException("Элемента под данным индексом не существует");
                return _buffer[index];
            }
            set
            {
                if (index < 0 || index >= _size) throw new ArgumentException("Элемента под данным индексом не существует");
                _buffer[index] = value;
            }
        }

        public void Add(T element)
        {
            if (_size == _capacity)
            {
                Capacity = _capacity == 0? 4: _capacity * 2;
            }
            _buffer[_size] = element;
            _size += 1;
        }

        public void Insert(int index, T element)
        {
            if (index < 0 || index > _size) throw new ArgumentException("Несуществующий индекс");
            if (_size == _capacity)
            {
                Capacity = _capacity == 0 ? 4 : _capacity * 2;
            }
            for(int i = _size; i > index; i--)
            {
                _buffer[i] = _buffer[i - 1];
            }
            _buffer[index] = element;
            _size += 1;
        }

        public void Erase(int index)
        {
            if (index < 0 || index >= _size) throw new ArgumentException("Несуществующий индекс");
            for(int i = index; i < _size - 1; i++)
            {
                _buffer[i] = _buffer[i + 1];
            }
            _buffer[_size - 1] = default;
            _size -= 1;
        }

        public bool Contains(T element)
        {
            for(int i = 0; i < _size; i++)
            {
                if (_buffer[i].Equals(element)) return true;
            }
            return false;
        }

        public int IndexOf(T element)
        {
            for(int i = 0; i < _size; i++)
            {
                if (_buffer[i].Equals(element)) return i;
            }
            return -1;
        }

        public void Clear()
        {
            for(int i = 0; i < _size; i++)
            {
                _buffer[i] = default;
            }
            _size = 0;
            Capacity = 4;
        }

        public void Reverse()
        {
            for(int i = 0; i <= (_size / 2) - 1; i++)
            {
                T rightEl = _buffer[i];
                _buffer[i] = _buffer[(_size - 1) - i];
                _buffer[(_size - 1) - i] = rightEl;
            }
        }



        public List<T> Filter(Predicate<T> condition)
        {
            List<T> newList = new List<T>();
            for(int i = 0; i < _size; i++)
            {
                if (condition(_buffer[i])) newList.Add(_buffer[i]);
            }
            return newList;
        }
    }
}
```
## Main
```
using System;
using System.Threading;

namespace homework;
class Program
{

    static void Main(string[] args)
    {

        List<int> health = new List<int>(4, 100);
        health[2] = 75;
        health.Add(50);
        health.Insert(0,200);
        health.Erase(3);

        for (int i = 0; i < health.Size; i++)
        {
            Console.WriteLine(health[i]);
        }
        Console.WriteLine();
        Console.WriteLine(health.Contains(100));
        Console.WriteLine(health.IndexOf(50));
        Console.WriteLine(health.IndexOf(999));
        Console.WriteLine();
        var wounded = health.Filter(hp => hp < 100);
        for (int i = 0; i < wounded.Size; i++)
        {
            Console.WriteLine(wounded[i]);
        }       
        Console.WriteLine(wounded.Size);
        Console.WriteLine();
        health.Reverse();
        for (int i = 0; i < health.Size; i++)
        {
            Console.WriteLine(health[i]);
        }
        health.Clear();
        Console.WriteLine(health.Capacity);
        Console.WriteLine(health.Size);
    }

}
```
# Задача 2
## Интерфейс
```
using System;
namespace homework
{
	public interface IPoolable
    {
        bool IsActive { get; }
        void Activate();
        void Deactivate();
        void Reset();
    }
}
```
## Классы
```
using System;
using System.Linq;
using static System.Net.Mime.MediaTypeNames;

namespace homework
{
    public class ObjectPool<T> where T: class, IPoolable, new()
    {
        private T[] _objects;
        private int _poolSize;

        public ObjectPool(int size)
        {
            if (size < 1) throw new ArgumentException("Размер пула не может быть меньше 1");
            _objects = new T[size];
            _poolSize = size;

            for(int i = 0; i < size; i++)
            {
                _objects[i] = new T();
                _objects[i].Deactivate();
            }
        }

        public T? Get()
        {
            for(int i = 0; i < _poolSize; i++)
            {
                if (!_objects[i].IsActive)
                {
                    _objects[i].Reset();
                    _objects[i].Activate();
                    return _objects[i];
                }
                
            }
            return null;
        }

        public void Return(T obj)
        {
            if (!_objects.Contains(obj)) throw new ArgumentException("Переданный объект не принадлежит пулу");
            obj.Deactivate();
        }

        public int ActiveCount
        {
            get
            {
                int cnt = 0;
                for(int i = 0; i < _poolSize; i++)
                {
                    if (_objects[i].IsActive) cnt++;
                }
                return cnt;
            }
        }

        public int AvailableCount
        {
            get
            {
                int cnt = 0;
                for (int i = 0; i < _poolSize; i++)
                {
                    if (!_objects[i].IsActive) cnt++;
                }
                return cnt;
            }
        }

        public void ReturnAll()
        {
            for(int i = 0; i < _poolSize; i++)
            {
                _objects[i].Deactivate();
            }
        }
    }

    public class Bullet: IPoolable
    {
        public bool IsActive { get; private set; }
        private float X;
        private float Y;
        public float Damage { get; private set; }

        public void Activate()
        {
            IsActive = true;
        }

        public void Deactivate()
        {
            IsActive = false;
        }

        public void Reset()
        {
            X = 0;
            Y = 0;
            Damage = 0;
        }
        public void Setup(float x, float y, float damage)
        {
            X = x;
            Y = y;
            Damage = damage;
        }

        public override string ToString()
        {
            return $"Bullet({X}, {Y}) dmg={Damage} [active={IsActive}]";
        }
    }

    public class ParticleEffect: IPoolable
    {
        public bool IsActive { get; private set; }
        public string EffectName { get; private set; }
        public float Duration { get; private set; }
        public float TimeAlive { get; private set; }

        public void Activate()
        {
            IsActive = true;
        }

        public void Deactivate()
        {
            IsActive = false;
        }

        public void Reset()
        {
            EffectName = "";
            Duration = 0;
            TimeAlive = 0;
        }

        public void Setup(string name, float duration)
        {
            EffectName = name;
            Duration = duration;
        }
        public override string ToString()
        {
            return $"Particle '{EffectName}' dur={Duration} alive={TimeAlive} [active={IsActive}]";
        }
    }
}


```
## Main
```
using System;
using System.Threading;

namespace homework;
class Program
{

    static void Main(string[] args)
    {
        // Создаём пул на 3 пули
        ObjectPool<Bullet> bulletPool = new ObjectPool<Bullet>(3);
        Console.WriteLine(bulletPool.AvailableCount); 
        Console.WriteLine(bulletPool.ActiveCount);

        // Берём пулю из пула
        Bullet? b1 = bulletPool.Get();
        b1?.Setup(10, 20, 25);
        Console.WriteLine(b1); 

        Console.WriteLine(bulletPool.AvailableCount);

        // Берём ещё две
        Bullet? b2 = bulletPool.Get();
        b2?.Setup(30, 40, 15);
        Bullet? b3 = bulletPool.Get();
        b3?.Setup(50, 60, 30);
        Console.WriteLine(bulletPool.AvailableCount);

        // Пул исчерпан
        Bullet? b4 = bulletPool.Get();
        Console.WriteLine(b4 == null);

        // Возвращаем одну пулю
        bulletPool.Return(b1);
        Console.WriteLine(bulletPool.AvailableCount);
        Console.WriteLine(b1.IsActive);

        // Снова берём - получим тот же объект, но сброшенный
        Bullet? reused = bulletPool.Get();
        Console.WriteLine(reused?.Damage); 
        reused?.Setup(70, 80, 50);
        Console.WriteLine(reused);

        // Возвращаем всё
        bulletPool.ReturnAll();
        Console.WriteLine(bulletPool.AvailableCount);

        // Пул частиц
        ObjectPool<ParticleEffect> particles = new ObjectPool<ParticleEffect>(5);
        ParticleEffect? p = particles.Get();
        p?.Setup("Explosion", 2.5f);
        Console.WriteLine(p); 
    }

}
```
