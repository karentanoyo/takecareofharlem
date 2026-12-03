# Take Care of Harlem

An interactive art piece where children's drawings come to life in real Harlem places. Each drawing was cut out from its paper and now walks, flies or swims through photos of the neighborhood, reacting to the people watching.

**Live site:** https://karentanoyo.github.io/takecareofharlem/

Inspired by teamLab's *Sketch Aquarium* (part of *Future World* at the ArtScience Museum, Singapore), where visitors' drawings are scanned and set loose in a projected scene.

## How to use it

| Action | What happens |
| --- | --- |
| Move your mouse or finger near a person | They run away from you |
| Tap a person | They spin with sparkles |
| Tap empty space | A ripple scatters everyone nearby |
| Tap the basketball (Rucker court) | It gets launched across the court |

**Controls bar**

- **+ Add drawings**: add photos of new drawings. The page cleans them up so they look scanned, cuts out each figure, and adds each one as a separate person.
- **Backgrounds**: MLK Playground, Park, Rucker court, PS 197, or **Your photo** to use any picture.
- **Movement**:
  - **Hop**: walk around the ground, getting smaller farther away.
  - **Fly**: float in the sky.
  - **Swim**: wiggle through the air like fish.
- **Paper removal**: raise it if paper is still showing around new drawings; lower it if parts of a drawing disappear.
- **Size**: makes everyone bigger or smaller.
- **Full screen** and **Hide controls**: for showing it on a projector. Press **H** to hide or show the controls, or **Esc** to bring them back.

Drawings you add stay in your browser and are not uploaded anywhere. They disappear when the page is refreshed.

## The backgrounds

- **MLK Playground**: Martin Luther King Playground, Harlem
- **Park**: a Harlem park in the fall
- **Rucker court**: Holcombe Rucker Park, Greg Marius Court, with a basketball the kids can kick around
- **PS 197**: the *Harlem is Home* mural at P.S. 197 John B. Russwurm, which carries the #TAKECAREOFHARLEM message this project is named after

## How it was made

- **Drawings:** each photo of the drawings was processed with Python and OpenCV. The program evened out the lighting so the paper turned white, made the colors stronger, found each outlined figure, separated them, and turned them upright.
- **Animation:** the page is plain HTML, CSS and JavaScript with no outside libraries. Everything is drawn on an HTML canvas about 60 times a second. Each background has a walking area marked by four corners, which is how people shrink as they walk into the distance. The basketball uses simple gravity and bounce physics.

## Files

`index.html` is the whole project in one file. The background photos and the 18 cut-out drawings are stored inside it.

## Running it locally

Download or clone this repository and open `index.html` in a web browser. No installation is needed.

## Credits

- Drawings by the children who took part in this project
- *Harlem is Home* mural by André Trenier
- Concept inspired by teamLab's *Sketch Aquarium*
