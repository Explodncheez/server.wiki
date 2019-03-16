**Sneak + Left Click:** Pet wolf/cat. Petting your pet after they kill something will make you congratulate them, and have a 1/3 chance of increasing Affection slightly.
**Right Click with Stick:** Play fetch with nearby wolves.
* Requires at least 1 heart Affection.
**Right Click with Bone:** Ride your pet wolf/cat like a horse.
* Requires at least 2 hearts Affection.
**Low Health:** Wolves and cats will refuse to attack anything when at low health. Higher Affections make your pet continue to fight at lower health. At max Affection, the wolf/cat will never stop fighting. Wolves/cats with the Reckless trait will also never stop attacking.

## Vocal Commands
Wolves and cats will respond to some things you say in chat. Additional things can be added to your command to specify certain pets. Your voice has a range of 30 blocks.

| Vocal Command (say in chat)  | Response  |
|---|---|
| sit  | All matching pets will sit.  |
|  stand | All matching pets will stand.  |
|  locate | All matching pets will glow.  |
| here  | All matching pets teleport to you.  |
| speak  |  All matching pets make sound. |
| down/chill  | All matching pets forget their target.  |

Additional things can be added to a command if the command is followed by a comma (,).
For instance, _“sit, wolves”_ will only make nearby wolves sit (and not cats).

Multiple conditions can be added by separating them with spaces.
Multiple conditions are evaluated as **OR** statements.
(eg. “_sit_, Bob _wolf trait:cryomancer_” will make all nearby pets that are **EITHER** named “Bob”, are a wolf, **OR** have the Cryomancer trait sit.)

| Target Selector  | Effect  | Format  |
|---|---|---|
| Name  | Targets by a specific name.  | **[NAME]**, or if the name has spaces,<br>**“[NAME WITH SPACES]”** (with quotation marks)  |
| Species  |  Targets by animal’s species. | **[SPECIES]**<br>(_wolf / wolves, cat / cats, parrot / parrots_, etc)
  |
| Age  | Targets by baby or adult.  | **[baby or adult]**<br>(things like _puppy, kitten_, etc work too)  |
| Trait  | Targets by a dog/cat’s traits.  | **[trait:TRAIT]**<br>(eg. _trait:cryomancer_ targets the cryomancer trait)  |
