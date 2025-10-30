## Feature: [Name]

**Branch:** `feature/colour-variants`

---

### 1. Summary

This is a fairly simple implementation of [SpaceOtter99's colour variants](https://github.com/SpaceOtter99/pokeemerald-expansion/tree/colour-variants). The only major difference is that I implemented a config file to more easily enable/disable this.

### 2. Functionality Added or Changed

* **[New Functionality]** Introduced 'variant colours', allowing a developer to reasonably easily, deterministically, change a Pokemon's colour to multiple variants via palette shifting (different to shiny-ness)
    * Apply global rules for all Pokemon to have all of their colours change.
    * Specify parts of a Pokemon's palette to shift instead, allowing for different coloured body parts while maintaining the same colour scheme otherwise.
    * Also allows for controlling saturation and luminance (i.e. grey to vibrant and black to white).

### 3. Technical Details for Developers

* This is enabled via the `include/config/variant_colours.h` config file and then modifying the `include/variant_colours.h` and potentially `src/pokemon.c` files.
    * Function `GetMonSpritePalFromSpecies` determines the appearance of the Pokemon generically (i.e. when there aren't personality values, IVs etc. - like if you were looking at it in the Pokedex).
    * Function `GetMonSpritePalFromSpeciesAndPersonality` determines the appearance of a specific Pokemon you or a trainer owns.
* `DEFAULT_SPECIES_VARIANT` in `include/variant_colours.h` defines the default for all Pokemon.
* `pokemon.c` has the line `ApplyMonSpeciesVariantToPaletteBuffer(species, isShiny, 0x00000000, sVariantPal);` uncommented by default: this allows you to either apply a default colour scheme to all Pokemon, or to specify palettes in individual Pokemon to change colours (e.g. change the fire in Cyndaquil's back to different colours while retaining the black/beige colour scheme otherwise).
```
// This will result in all Pokemon having colour variants affecting their entire palette (i.e. all of their colours), where each colour will shift
// up to 90 degrees. 
// This is a fairly abstract concept, but if you check the Hue section [here](https://oklch.com/#0.7,0.1,209.91,100), you can see that e.g. a Pokemon's
// red colours could shift 90 degrees to shades of red, orange and yellow, or a blue colours shifting to purple and pink shades.
// Changing the 90 to 30 will only allow for a much narrower spectrum of colours (e.g. deep green to cyan), meanwhile changing it to 360 would 
// essentially have a Pokemon have all kinds of colour variants.
#define DEFAULT_SPECIES_VARIANT \
  {                             \
      PAL1(1, 15),              \
      HCL1(90, 0, 0, FALSE),    \
  }
```
* The lines `// ApplyCustomRestrictionToPaletteBuffer(50, 110, 0, 200, 0, 160, sVariantPal);` in `pokemon.c` are commented out (one in `GetMonSpritePalFromSpecies` and one in `GetMonSpritePalFromSpeciesAndPersonality`. If you uncomment these and comment out the lines above (`ApplyMonSpeciesVariantToPaletteBuffer), a developer can instead override a Pokemon's entire colour scheme.
    * This is most obviously imagined as 'shadow' Pokemon appearing as a dark purple (using the values included in that line), but could also be used to show e.g. paralyzed Pokemon with a yellow tint, frozen Pokemon in a light blue tint, or fainted Pokemon as light and unsaturated.
```
// results in shadowy Pokemon
    // ApplyMonSpeciesVariantToPaletteBuffer(species, isShiny, 0x00000000, sVariantPal);
    ApplyCustomRestrictionToPaletteBuffer(50, 110, 0, 200, 0, 160, sVariantPal);
```
* Using the colour space:
    * Min is 0, max is 255. these numbers represent the ‘available’ colours’ minimum and maximum value (the range of colours to remap each Pokemon’s palette to, in order of hue, chroma (saturation), luminance (brightness))
    * Default is essentially (0, 255, 0, 255, 0, 255) - no changes will happen
    * Setting the first two values to 50, 110 results in each Pokemon’s colours appearing in the range of (redish-purple to blueish-purple) but retain its default saturation/brightness.
    * Keeping them the same e.g. 100,100 will result in every palette being mapped to the same colour i.e. solid
    * Calculate the colour range using (hue / 360) * 255. Find the hue at https://oklch.com/#0.7,0.1,313.53,100
    * 0, 255, 100, 255, 0, 255 results in each Pokemon retaining its original colour scheme and brightness, but by raising the floor value of its chroma, it will look more saturated. Doing the opposite (0, 150) will wash out the colours.
    * 0, 255, 0, 255, 100, 255 results in each Pokemon retaining its original colour scheme and saturation, but will look brighter. 0, 200 will make it look darker.
### 4. How to Test

Provide clear, step-by-step instructions for another developer to verify your work.

**Prerequisites:**
* xxx.

**Manual Test Steps:**
1.  Set the DEFAULT_SPECIES_VARIANT value, or set Pokemon-specific values, and ensure the two lines in pokemon.c with ApplyMonSpeciesVariantToPaletteBuffer are uncommented. Alternatively, ensure the two lines in pokemon.c with ApplyCustomRestrictionToPaletteBuffer are uncommented and you have added a colour scheme to its arguments.
1.  Compile the project with the `make clean` and `make` commands.
2.  Start a new game.
3.  Use the debug menu to give yourself 6x Bulbasaurs (if using ApplyMonSpeciesVariantToPaletteBuffer) or 1x any Pokemon (if using ApplyCustomRestrictionToPaletteBuffer).
4.  View them in the Pokemon menu/PC. They will very likely have different colour schemes (there are 8 different colour schemes to be assigned, where one colour scheme is the default palette).

### 5. Screenshots / Video
Screenshots taken from [here](https://github.com/SpaceOtter99/pokeemerald-expansion/tree/colour-variants?tab=readme-ov-file#variant-colours)

![Colour variants](https://github.com/SpaceOtter99/pokeemerald-expansion/raw/colour-variants/pokemonVariations.jpeg)

![Colour variants](https://github.com/SpaceOtter99/pokeemerald-expansion/raw/colour-variants/pokemonShadow.jpeg)

### 6. Known Issues / Future Work

* This does not affect follower/overworld/PC menu sprite palettes.
