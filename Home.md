using System;
using Microsoft.Xna.Framework;
using Terraria;
using Terraria.ModLoader;

namespace TerraVerse
{
	public class DirtSpell : projectile
	{
		
		projectile.name = "Magic";
		projectile.damage = 11;
		projectile.magic = true;
		projectile.width = 24;
		projectile.hight = 28;
		projectile.toolTip = "Yummy there's a worm!!!";
		projectile.useTime = 29;
		projectile.useAnimation = 30;
		projectile.useStyle = 5;
		projectile.noMelee = true;
		projectile.knockback = 1;
		projectile.value = 1;
		projectile.rare = 1;
		projectile.mana = 10;
		projectile.useSound = 21;
		projectile.autoReuse = false;
		projectile.shootSpeed = 5f
	}
}