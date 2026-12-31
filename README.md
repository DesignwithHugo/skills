# Claude skills by DesignwithHugo

## prompt-refiner

Give it a rough idea and it returns a ready-to-use prompt, tells you what is missing, and asks at most 3 questions to improve it. The prompts work in ChatGPT, Claude or Gemini.

## Meta skills

Skills about choosing, finding, improving and running skills and work. Each installs on its own.

- **skill-compass**: Picks the two or three installed skills that fit a task, orders them, and checks the result.
- **skill-scout**: Finds and vets outside skills before you install them, and proposes only the safe ones.
- **skill-evolve**: Improves one skill by measuring it: test cases, a fixed grader, gates, a holdout and your approval.
- **model-picker**: Recommends which Claude model and effort level fits a task, and how to spend less.
- **orchestrate**: Decides when to use subagents, how many, how to brief them and how to verify their work.
- **loop-until-done**: Runs a task unattended in fix and verify passes until written criteria pass, judged by a separate evaluator.
- **themed-rounds**: Runs N rounds of improvement on a whole piece of work, one theme per round.
- **studio-cycle**: Runs any product, brand or document as a small design studio: brief, at most 3 changes, checks, independent review.

skill-compass already knows when to use each skill in this repo, and has a short list to fill in with your own. model-picker carries prices and model names with the date they were checked, so confirm them before you rely on them. skill-evolve follows the method of [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) and [GEPA](https://github.com/gepa-ai/gepa).

## Install in Claude

1. Customize > Plugins > Add > Add marketplace
2. Paste `DesignwithHugo/skills`
3. Install the skills you want
4. Turn on "Sync automatically" to receive updates, or use "Check for updates" whenever you want

## Install in Claude Code

```
/plugin marketplace add DesignwithHugo/skills
/plugin install prompt-refiner@designwithhugo-skills
```

Change `prompt-refiner` to the name of any other skill above.

To update: `/plugin marketplace update designwithhugo-skills`

## En español

**prompt-refiner**: le das una idea a medias y te regresa un prompt listo para usar, te dice qué le falta y te hace máximo 3 preguntas para mejorarlo.

Habilidades para elegir, buscar, mejorar y coordinar otras habilidades y el trabajo:

- **skill-compass**: elige las dos o tres habilidades instaladas que le sirven a una tarea, las ordena y revisa el resultado. Ya conoce todas las de este repositorio; agrega las tuyas a su lista.
- **skill-scout**: busca y revisa habilidades de fuera antes de instalarlas, y solo propone las que pasan la revisión.
- **skill-evolve**: mejora una habilidad midiéndola: casos de prueba, un evaluador fijo, filtros y tu aprobación.
- **model-picker**: recomienda qué modelo de Claude y qué nivel de esfuerzo le va a una tarea, y cómo gastar menos.
- **orchestrate**: decide cuándo usar subagentes, cuántos, cómo darles instrucciones y cómo verificar su trabajo.
- **loop-until-done**: trabaja sin supervisión en vueltas de arreglar y verificar hasta cumplir criterios escritos, con un evaluador aparte.
- **themed-rounds**: hace N rondas de mejora sobre un trabajo completo, un tema por ronda.
- **studio-cycle**: trabaja un producto, marca o documento como un estudio pequeño: brief, máximo 3 cambios, revisiones y una evaluación independiente.

1. Customize > Plugins > Add > Add marketplace
2. Pega `DesignwithHugo/skills`
3. Instala las habilidades que quieras
4. Activa "Sync automatically" para recibir las actualizaciones

## License

[MIT](LICENSE)
