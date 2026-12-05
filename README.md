# LDev's Study Studio

Plugin de Claude Code: tutor de estudio con método LD (clases por bloques, exámenes y seguimiento de errores).

## Instalación

```
/plugin marketplace add LDWinter/ldevs-study-studio
/plugin install ldevs-study-studio@ldevs-study-studio
```

Prueba local: `claude --plugin-dir .`

## Uso

`/ldevs-study-studio:estudiar [materia o tema]`, o frases como «repasemos X», «sigamos con X», «tomame un simulacro de X».

La primera vez hace un onboarding corto y guarda tu perfil en `~/.claude/estudio/perfil.md`.
Cada materia lleva `clase/`, `clase/examenes/` y `PROGRESO.md` en su carpeta.

Opcional: Chromium, Chrome o Brave (o pandoc) para pasar la guía final a PDF.

## Qué hace

Te acompaña a estudiar un tema: arma clases divididas en bloques cortos, toma exámenes de práctica y registra tus errores para repasarlos después. Todo se maneja desde Claude Code, sin configuración extra.

## Licencia

MIT (ver `LICENSE`).
