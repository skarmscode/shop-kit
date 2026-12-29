# Recipe: CAD and machining

Goal: Claude knows the shop's software, machines and materials, has the tools to build and inspect solid models on this PC, and has done one real part with the owner from start to finish.

For a shop owner this is usually the main use. Spend the time here.

## First: the owner's rule on technical data

Read the "Sensitive data" section of the identity file. If the owner said some drawings or technical data must not go into a cloud service, that rule decides what you may open, read or write here. When in doubt about a specific file, ask before opening it. Pick uncontrolled parts for everything in this recipe unless the owner says otherwise.

## Find out (only what `systems.md` does not already say)

1. CAD and CAM software and versions.
2. Machines: make, model, control, and what each is mainly used for.
3. Materials they run most, and their usual tooling suppliers.
4. Where drawings, models and programs are kept, and how revisions are named.
5. The jobs that eat their time: first drafts of models, families of similar parts, checking programs, setup sheets, feeds and speeds, tolerance stack-ups, drawing notes, inspection plans, quoting from a drawing.

Record all of it in `systems.md` under CAD and machining.

## Set up the toolbox (ask first)

1. **A work folder outside the vault**, for example `~/cad-work/`, one subfolder per part: the script, the exported files, the pictures. The vault gets a note pointing to it. Ask where they would like it; next to their existing part files is often best.
2. **Scripted CAD.** Python with CadQuery lets Claude write a short script that builds a parametric solid and exports a STEP file their CAD opens. It can also open an existing STEP file and measure it.
   - Check the CadQuery install instructions (https://cadquery.readthedocs.io) for the Python versions it currently supports.
   - Install that Python with winget, create a virtual environment at `~/cad-env`, and install CadQuery inside it.
   - Test: build a 1 inch cube, export it as STEP, and have the owner open it in their CAD and measure it.
3. **A way to look at a model.** Set up a small script that renders a model to PNG pictures from a few angles, so you can check your own work by eye and show the owner without opening CAD. Use whatever installs cleanly on this PC (CadQuery's own drawing export with a converter, or a mesh render), and test it on the cube.
4. **Their CAD's own scripting, if it has it.** Many CAD and CAM programs can run macros or scripts. Find out whether theirs can, and in what language. If so, Claude can write macros they run inside the program. Record what you find; do not install anything into their CAD during setup.

If any install fails, write down the error in the setup log, write a todo, and carry on. Everything under "no extra software" below still works.

## What Claude can do here

With no extra software:

- Read a drawing (PDF, image, or a phone photo) and report what is missing or inconsistent: undimensioned features, tolerances that cannot stack, units, notes.
- Machining math: feeds and speeds from the tool maker's data, thread and fit lookups from the standards, tolerance stack-ups, weights from volume and material. Show the working.
- Read a G-code program as text: explain it line by line, list the tools, offsets and feeds it uses, compare it with the setup sheet, and point out anything that looks wrong for the owner to check.
- Write setup sheets, inspection sheets, work instructions and travelers in the owner's format.

With the toolbox:

- Build a solid model from a dimensioned drawing, a sketch, or a photo plus measurements, and export STEP.
- Change one dimension and regenerate. Produce a whole family of parts from a table of sizes.
- Open an existing STEP file, measure it, and compare two revisions to list what changed.
- Render pictures of a model for a quote, a web page or a work instruction.

What it does not do: it does not see inside their CAM, it does not generate proven toolpaths, and it has never touched the machine. Tool paths come from their CAM and their judgment.

## Do one real part together

This is the step that shows the owner what they have. Do it during setup if there is time, otherwise write it as the first todo.

1. Ask them to pick a simple real part they know well, turned or prismatic, that is not controlled.
2. Build it from their drawing or their measurements as a script with named dimensions. Render it and check it yourself before showing it.
3. They open the STEP in their CAD and measure it against the drawing. Fix what is off.
4. Have them ask for a change ("make the bore ten thousandths bigger", "give me this in three lengths") and regenerate it in front of them.
5. Write a note in the business's project folder: what was built, where the files are, what worked, what they want next.

## Rules for any model or program Claude produces

- Every dimension is a named value with its source beside it: the drawing, a measurement, the owner's statement, or an assumption. Never present an assumed dimension as real.
- Claude's output is a draft. The owner checks it in their own CAD or CAM and proves it out before metal is cut. Say this once when handing over a first model, not every time.
- Model scripts and exports stay in the work folder, not in the vault.

Done when: the section in `systems.md` is written, the toolbox is installed and tested or its failures are logged as todos, and the first part is either done or is a todo.
