The goal of this tutorial is to show you how to create your own ability blueprint.

# Creating your own ability
## Steps
1. Create a class and extend (directly or indirectly) from `Ability`.
2. Overwrite `Ability#enableAbility`, `Ability#disableAbility`, `Ability#isAbleToReceiveEvents`, `Ability#onRegister` and `Ability#onUnregister` as needed.
3. Create a [Codec](https://forge.gemwire.uk/wiki/Codecs) for your ability. This codec specifies how to serialize an instance of this ability blueprint.
4. Register your newly created ability blueprint.
5. (Optional) Add a new file to `configured_ability` which uses your newly created ability.
6. Enjoy :)