# Задача 1
## Классы
```
using System;
namespace homework
{
 public class Player
 {
  private int kills;
  private int gold;

  public string Name { get; private set; }
  public int Kills
  {
   get => kills;
   private set
   {
    int oldKills = kills;
    if (value == oldKills) return;
    kills = value;
   }
  }

  public int Gold
  {
   get => gold;
   private set
   {
    int oldGold = gold;
    if (value == oldGold) return;
    gold = value;
   }
  }

  public Player(string inputName)
  {
   Name = inputName;
  }

  public event Action<string, int>? StatChanged;

  public void AddKill()
  {
   Kills++;
            StatChanged?.Invoke("Kills", Kills);
        }
  public void AddGold(int amount)
  {
   Gold = Math.Max(0, Gold + amount);
   StatChanged?.Invoke("Gold", Gold);
  }
 }

 public class AchivementSystem
 {

  public List<string> Unlocked = new List<string>();

  private void UnlockAchivement(string achivementName)
  {
   if (Unlocked.Contains(achivementName)) return;
   Unlocked.Add(achivementName);
            Console.WriteLine($"Достижение разблокировано: {achivementName}");
        }
  public void Check(string stat, int value)
  {
   if(stat == "Kills")
   {
    if (value >= 1) UnlockAchivement("Первая кровь");

    if (value >= 10) UnlockAchivement("Охотник");

            }
   if(stat == "Gold")
   {
    if (value >= 100) UnlockAchivement("Богач");

            }

  }
 }

}
```
## Main
```
using System;
namespace homework;
class Program
{

    static void Main(string[] args)
    {
        Player player = new Player("игрок");

        AchivementSystem playerAchivementSystem = new AchivementSystem();

        player.StatChanged += playerAchivementSystem.Check;

        player.AddKill();
        for(int i = 0; player.Kills <= 10; i++)
        {
            player.AddKill();
        }

        player.AddGold(150);

        foreach(string achivement in playerAchivementSystem.Unlocked)
        {
            Console.Write($"{achivement}, ");
        }

    }

}
```

# Задача 2
## Класс DamageProcessor
```
using System;
using System.Collections.Generic;
namespace homework
{
 public class DamageProcessor
 {
  private List<Func<float, float>> modifiers = new List<Func<float, float>>();

        public void AddModifier(Func<float, float> modifier)
  {
   modifiers.Add(modifier);
  }

  public void RemoveLastModifier()
  {
   if(modifiers.Count > 0)
   {
    modifiers.Remove(modifiers[modifiers.Count - 1]);
   }
  }

        public float Process(float baseDamage)
  {
   float currentDamage = baseDamage;

   if(modifiers.Count > 0)
   {
    foreach(var modifier in modifiers)
    {
     currentDamage = modifier(currentDamage);
    }
   }

   return currentDamage;
  }
    }

}
```
## Main
```
using System;
namespace homework;
class Program
{

    static void Main(string[] args)
    {
        DamageProcessor damageProcessor = new DamageProcessor();

        damageProcessor.AddModifier(dmg => dmg * 2.0f);
        damageProcessor.AddModifier(dmg => dmg - 10.0f);
        damageProcessor.AddModifier(dmg => Math.Max(1.0f, dmg * 0.5f));

        float result1 = damageProcessor.Process(30.0f);
        Console.WriteLine($"Итоговый урон: {result1}");

        damageProcessor.RemoveLastModifier();
        float result2 = damageProcessor.Process(30.0f);
        Console.WriteLine($"Итоговый урон без защиты от огня: {result2}");

    }

}
```

# Задача 3
## Класс EventBus
```
using System;
using System.Collections.Generic;
namespace homework
{
 public class EventBus
 {
  private Dictionary<string, Action<string>?> subscribers = new Dictionary<string, Action<string>?>();

  public void Subscribe(string eventName, Action<string> handler)
  {
   if (subscribers.ContainsKey(eventName))
   {
    subscribers[eventName] += handler;
   }
   else subscribers.Add(eventName, handler);
  }

  public void Unsubscribe(string eventName, Action<string> handler)
  {
   if (subscribers.ContainsKey(eventName))
   {
    subscribers[eventName] -= handler;
   }

        }

  public void Publish(string eventName, string data)
  {
   if (subscribers.ContainsKey(eventName))
   {
    subscribers[eventName]?.Invoke(data);
   }
  }
    }

}
```
## Main
```
using System;
namespace homework;
class Program
{

    static void Main(string[] args)
    {
        EventBus eventBus = new EventBus();

        void LogSystem(string msg)
        {
            Console.WriteLine($"[Лог] {msg}");
        }

        void UISystem(string msg)
        {
            Console.WriteLine($"[Интерфейс] {msg}");
        }

        void SoundSystem(string msg)
        {
            Console.WriteLine($"[Звук] {msg}");
        }

        eventBus.Subscribe("EnemyKilled", LogSystem);
        eventBus.Subscribe("EnemyKilled", UISystem);

        eventBus.Subscribe("ItemPicked", LogSystem);
        eventBus.Subscribe("ItemPicked", SoundSystem);


        eventBus.Publish("EnemyKilled", "Гоблин повержен");

        eventBus.Publish("ItemPicked", "Поднят зелье здоровья");

        eventBus.Unsubscribe("EnemyKilled", LogSystem);
        eventBus.Publish("EnemyKilled", "Скелет повержен");
    }

}
```
