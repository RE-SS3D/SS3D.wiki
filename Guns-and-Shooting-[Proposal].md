# Shooting System

The shooting system will work similarly to the previous SS13 system:

**Shooting a non-creature object:**
- Bullet fired at object. Damage is caused depending on what the object is (object may break or may simply absorb bullet)

**Shooting a creature:**
- The body-part selection control is applied (if possible), and the bullet will be fired at that body part.
- This occurs no matter where on the player is clicked.
- To ensure the player understands that it doesn't matter where on the opponent's body the player clicks, special highlighting could occur on the body part the player has pre-selected, no matter where on the opponent's body the player is hovering.

Additionally, there is a chance of missing. Missing should occur with creatures, and may (up to us) occur with non-creature objects. With smaller body parts, missing should occur more often. Accuracy may also in the future be dependent on some player attributes.

# Gun variation

There will be multiple guns in the game. All 'guns' that shoot projectile-like things will operate in the same way. In some cases, e.g. shotguns, multiple bullets could be shot, with a given 'spread' for bullets.

Additionally, whilst guns will be shot in the same way, bullets can apply different forms of damage. A taser still uses the same bullet system but will only shock the player, and lasers will apply burning damage.

# Unresolved Questions

- Bullets could be either ray-traced or projectiles. Ray-traced is simpler and safer from a networking perspective. Either should be visible when or after firing the bullet.
- The hit/miss system could be implemented by applying a variable amount of degrees offset to the initial intended bullet direction. This automatically means smaller body parts are harder to hit in a very natural way.

# Comments
This whole page should be given the comment/suggestion status, as it have not been agreed upon by the community.