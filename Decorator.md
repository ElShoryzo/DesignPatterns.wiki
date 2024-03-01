El patrón **Decorator** es utilizado en los casos en donde una clase pueda tener diferentes variantes, cada una con un comportamiento diferente. Se crea una clase original a la cual se le pueden ir agregando decoradores para que vaya cambiando su comportamiento.

# Abstracción
Para comenzar se crea una interfaz / clase abstracta que incluya los métodos que pueden tener un diferente comportamiento según la variante.

```C#
// Crear interfaz que tendra metodos que pueden cambiar su comportamiento en implementaciones
public interface IPlayer
{
    int GetRemainingHP();
    int GetTotalDamage();
    int GetTotalDefense();
    void AttackPlayer(IPlayer enemy);
    void Defend(int incomingAttack);
}
```

# Clase Concreta Base
Crear la clase concreta de la que después se ramificará en sus variantes, dicha clase debe de implementar la abstracción y dar un comportamiento base a la entidad.

```C#
// Clase concreta de la entidad default sin modificadores
public class Player : IPlayer
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public int Health { get; private set; }
    public int Attack { get; private set; }
    public int Defense { get; private set; }
    public Player(Guid id, string name, int health, int attack, int defense)
    {
        Id = id;
        Name = name;
        Health = health;
        Attack = attack;
        Defense = defense;
    }
    public int GetRemainingHP() => Health;
    public void AttackPlayer(IPlayer enemy) => enemy.Defend(GetTotalDamage());
    public void Defend(int incomingAttack)
    {
        int statsDiff = incomingAttack - GetTotalDefense();
        int damageTaken = statsDiff < 0 ? 0 : statsDiff;
        var newHealth = Health - damageTaken;
        Health = newHealth < 0 ? 0 : newHealth;
        Console.WriteLine($"{Name}'s HP: {Health}");
    }
     public int GetTotalDamage() => Attack;
     public int GetTotalDefense() => Defense;
}
```

# Clase Decorador
Se crea la clase que funcionará como ayuda al crear las variantes de la clase inicial, esta clase también debe de heredar de la abstracción. Recibe por parámetro de constructor un objeto del tipo de la abstracción para guardarlo en un atributo. Las implementaciones para esta clase suelen llamar a las implementaciones del atributo guardado.

```C#
public class PlayerDecorator : IPlayer
{
    public IPlayer Player { get; set; }
    public PlayerDecorator(IPlayer player)
    {
        Player = player;
    }
    // Las implementaciones en el decorator deben de ser virtuales porque se 
    // debe de poder modificar su comportamiento con override
    public virtual int GetRemainingHP() => Player.GetRemainingHP(); 
    public virtual void AttackPlayer(IPlayer enemy) => Player.AttackPlayer(enemy);

    public virtual void Defend(int incomingAttack) => Player.Defend(incomingAttack);

    public virtual int GetTotalDamage() => Player.GetTotalDamage();

    public virtual int GetTotalDefense() => Player.GetTotalDefense();
}
```

# Clase Variante
Se crea la clase variante, la cual hereda de la clase decorador, en dicha clase se le puede dar una nueva implementación a uno o varios procesos de la entidad original.

```C#
public class SwordPlayerDecorator : PlayerDecorator
{
    public ISword Sword { get; set; }
    public SwordPlayerDecorator(IPlayer player, ISword sword) : base(player) 
    {
        Sword = sword;
    }
    // En caso de crear una nueva implementacion con override de un metodo, 
    // se debe de crear una nueva implementacion de otros metodos que utilicen dicho metodo,
    // en este caso, se crea una nueva implementacion de AttackPlayer debido a que cambio 
    // la implementacion de GetTotalDamage, la cual es necesaria para AttackPlayer
    public override void AttackPlayer(IPlayer enemy) => enemy.Defend(GetTotalDamage());
    public override int GetTotalDamage() => Player.GetTotalDamage() + Sword.GetDamage();
}
```