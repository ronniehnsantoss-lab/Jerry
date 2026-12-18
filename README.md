# Jerry & Friends (Minecraft 1.20.1 / Forge 47.3.0 / GeckoLib 4)

Mod ID: `jerryfriends`

## Dependencias (runtime)
- Forge 47.3.0+
- GeckoLib 4 (forge-1.20.1, 4.4.9+)
- TACZ (Timeless and Classics Zero) - id `tacz`

## Build
    ./gradlew build
O jar sai em `build/libs/`. No GitHub Actions o jar e enviado como artifact (`jerryfriends-mod`).

## Testando a cena
1. Pegue os ovos de spawn na aba "Spawn Eggs" do criativo (Meal, Mr. Pickles, Jerry, Amigo).
2. Spawne Meal, Jerry e Amigo, depois o Mr. Pickles a ate 30 blocos do Meal.
3. Quando o Mr. Pickles morrer: Jerry late, Amigo fala, os dois correm ate o Meal,
   comemoram por 3s e passam a seguir o jogador mais proximo.
4. `/resetarhistoria` zera as travas das falas e reinicia os aliados para testar de novo.

## Bazuca
O Meal tenta segurar `tacz:modern_kinetic_gun` (GunId `tacz:rpg7`). Se nao existir, usa
`jerryfriends:bazuca` (clique direito dispara foguete explosivo). IDs ajustaveis em
`util/BazookaProvider.java`.
