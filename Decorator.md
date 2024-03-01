El patrón **Decorator** es utilizado en los casos en donde una clase pueda tener diferentes variantes, cada una con un comportamiento diferente.

Para comenzar se crea una interfaz / clase abstracta que incluya los métodos que pueden tener un diferente comportamiento según la variante.

# Abstracción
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