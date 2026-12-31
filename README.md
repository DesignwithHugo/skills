# Meta skills by DesignwithHugo

A general purpose bundle of nine skills for working with AI: choose, find, improve and run skills, prompts and work of any kind.

- **Self-contained.** No accounts, API keys, scripts or other skills needed. Each skill is one text file that works alone, and they work better together.
- **Flexible.** They fit any field. Every skill ends with an "Adapt it" section that says what to change and what to do when a tool, such as subagents or web search, is missing.

## The skills

- **skill-compass**: Picks the two or three installed skills that fit a task, orders them, and checks the result.
- **skill-scout**: Finds and vets outside skills before you install them, and proposes only the safe ones.
- **skill-evolve**: Improves one skill by measuring it: test cases, a fixed grader, gates, a holdout and your approval.
- **prompt-refiner**: Turns a rough idea into a ready-to-use prompt for ChatGPT, Claude or Gemini, with a critique and at most 3 questions per round.
- **model-picker**: Recommends which Claude model and effort level fits a task, and how to spend less.
- **orchestrate**: Decides when to use subagents, how many, how to brief them and how to verify their work.
- **loop-until-done**: Works unattended in fix and verify passes until written criteria pass, judged by a separate evaluator.
- **themed-rounds**: Runs N rounds of improvement on a whole piece of work, one theme per round.
- **studio-cycle**: Improves a product, brand or document in small finished releases: brief, at most 3 changes, checks, independent review.

model-picker lists Claude's model names and prices with the date they were checked, so confirm them before you rely on them.

## Install in Claude

1. Customize > Plugins > Add > Add marketplace
2. Paste `DesignwithHugo/skills`
3. Install **meta-skills** for all nine, or only the ones you want. Don't install both, or you will see each skill twice.
4. Turn on "Sync automatically" to receive updates, or use "Check for updates" whenever you want

## Install in Claude Code

```
/plugin marketplace add DesignwithHugo/skills
/plugin install meta-skills@designwithhugo-skills
```

For a single skill, use its name instead: `/plugin install prompt-refiner@designwithhugo-skills`

To update: `/plugin marketplace update designwithhugo-skills`

## Make them yours

Copy any `SKILL.md` from `plugins/`, edit its "Adapt it" points, and save it as your own skill. They are plain Markdown, so you can also paste one into another AI assistant's instructions.

## En español

Un paquete de nueve habilidades de uso general para trabajar con IA: elegir, buscar, mejorar y usar habilidades, prompts y trabajo de cualquier tipo. No necesita cuentas, claves ni otras habilidades. Cada una funciona sola y termina con una sección ("Adapt it") que dice qué puedes cambiar.

- **skill-compass**: elige las dos o tres habilidades instaladas que le sirven a una tarea, las ordena y revisa el resultado.
- **skill-scout**: busca y revisa habilidades de fuera antes de instalarlas, y solo propone las que pasan la revisión.
- **skill-evolve**: mejora una habilidad midiéndola: casos de prueba, un evaluador fijo, filtros y tu aprobación.
- **prompt-refiner**: convierte una idea a medias en un prompt listo para usar, te dice qué le falta y te hace máximo 3 preguntas por ronda.
- **model-picker**: recomienda qué modelo de Claude y qué nivel de esfuerzo le va a una tarea, y cómo gastar menos.
- **orchestrate**: decide cuándo usar subagentes, cuántos, cómo darles instrucciones y cómo verificar su trabajo.
- **loop-until-done**: trabaja sin supervisión en vueltas de arreglar y verificar hasta cumplir criterios escritos, con un evaluador aparte.
- **themed-rounds**: hace N rondas de mejora sobre un trabajo completo, un tema por ronda.
- **studio-cycle**: mejora un producto, marca o documento en entregas pequeñas y terminadas: brief, máximo 3 cambios, revisiones y una evaluación independiente.

1. Customize > Plugins > Add > Add marketplace
2. Pega `DesignwithHugo/skills`
3. Instala **meta-skills** para tener las nueve, o solo las que quieras. No instales las dos cosas, o verás cada habilidad repetida.
4. Activa "Sync automatically" para recibir las actualizaciones

## Credits

skill-evolve follows the method of [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) and [GEPA](https://github.com/gepa-ai/gepa).

## License

[MIT](LICENSE)
