import React, { useState } from 'react';

export default function TableroGrupos() {
  const [grupos, setGrupos] = useState([
    {
      nombre: 'CAPS 1',
      personas: [
        { nombre: 'Garay Carolina' },
        { nombre: 'Morresi Mariana' },
        { nombre: 'Neamat Micaela' },
        { nombre: 'Gomez Ruth' },
      ],
    },
    {
      nombre: 'CAPS 2',
      personas: [
        { nombre: 'Marianela Vidal' },
        { nombre: 'Olga Mignola' },
        { nombre: 'Maldonado Victoria' },
        { nombre: 'Andrea Rodriguez' },
      ],
    },
    {
      nombre: 'CAPS 3',
      personas: [
        { nombre: 'Brandan M Carmen' },
        { nombre: 'Tania Valero' },
        { nombre: 'Debora Besacho' },
        { nombre: 'Claudia Bustamante' },
      ],
    },
    {
      nombre: 'CAPS 4',
      personas: [
        { nombre: 'Noemi Puita' },
        { nombre: 'Alicia Salinas' },
        { nombre: 'Soledad Cari' },
        { nombre: 'Sandra Sandobal' },
      ],
    },
    {
      nombre: 'CAPS 5',
      personas: [
        { nombre: 'Sergio Olivo' },
        { nombre: 'Vilma Alarcon' },
        { nombre: 'Vanesa Toro' },
        { nombre: 'Benitez Herminia' },
      ],
    },
    {
      nombre: 'CAPS 6',
      personas: [
        { nombre: 'Otazo Gabriela' },
        { nombre: 'Marcelo Roca' },
        { nombre: 'Lidia Peinepil' },
      ],
    },
    {
      nombre: 'CAPS 7',
      personas: [
        { nombre: 'Yesica Manrique' },
        { nombre: 'Elide Gutierrez' },
        { nombre: 'Alejandro Hassan' },
      ],
    },
    {
      nombre: 'CAPS 8',
      personas: [
        { nombre: 'Priscila Avila' },
        { nombre: 'Oyola Johanna' },
        { nombre: 'Neiman Tamara' },
      ],
    },
    {
      nombre: 'CAPS 9',
      personas: [
        { nombre: 'Muraco Noelia' },
        { nombre: 'Kusznir Carolina' },
        { nombre: 'Duarte Pablo' },
        { nombre: 'Adriana Arreguez' },
      ],
    },
    {
      nombre: 'Jubilación',
      personas: [],
    },
  ]);

  const [personaArrastrada, setPersonaArrastrada] = useState(null);

  const iniciarDrag = (persona, grupoOrigenIndex) => {
    setPersonaArrastrada({ persona, grupoOrigenIndex });
  };

  const permitirDrop = (e) => {
    e.preventDefault();
  };

  const obtenerColorGrupo = (grupo) => {
    if (grupo.nombre === 'Jubilación') {
      return 'bg-slate-200 border-slate-400';
    }

    const cantidad = grupo.personas.length;
    if (cantidad >= 4) {
      return 'bg-green-100 border-green-300';
    }

    if (cantidad === 3) {
      return 'bg-yellow-100 border-yellow-300';
    }

    return 'bg-red-100 border-red-300';
  };

  const obtenerSubgrupos = (cantidad) => {
    if (cantidad >= 4) {
      return ['Turno mañana', 'Turno tarde'];
    }

    if (cantidad === 3) {
      return ['Turno mañana', 'Turno intermedio', 'Turno tarde'];
    }

    return [];
  };

  const moverPersona = (grupoDestinoIndex) => {
    if (!personaArrastrada) return;

    const { persona, grupoOrigenIndex } = personaArrastrada;

    if (grupoOrigenIndex === grupoDestinoIndex) return;

    const nuevosGrupos = grupos.map((grupo) => ({
      ...grupo,
      personas: [...grupo.personas],
    }));

    nuevosGrupos[grupoOrigenIndex].personas = nuevosGrupos[
      grupoOrigenIndex
    ].personas.filter((p) => p.nombre !== persona.nombre);

    let personaActualizada = { ...persona };

    if (
      nuevosGrupos[grupoDestinoIndex].nombre === 'Jubilación' &&
      !persona.fechaJubilacion
    ) {
      const fecha = prompt(
        `Ingrese la fecha de jubilación para ${persona.nombre} (ej: 03/2027)`
      );

      personaActualizada.fechaJubilacion = fecha || 'Sin fecha';
    }

    nuevosGrupos[grupoDestinoIndex].personas.push(personaActualizada);

    setGrupos(nuevosGrupos);
    setPersonaArrastrada(null);
  };

  return (
    <div className="min-h-screen bg-slate-100 p-4 overflow-hidden">
      <div className="mb-4">
        <h1 className="text-2xl font-bold text-slate-800">
          Organización Estratégica de Equipos
        </h1>

        <p className="text-slate-600 text-sm mt-1">
          Arrastrá personas entre grupos para reorganizar la estructura.
        </p>
      </div>

      <div className="grid grid-cols-5 gap-3">
        {grupos.map((grupo, index) => (
          <div
            key={grupo.nombre}
            onDragOver={permitirDrop}
            onDrop={() => moverPersona(index)}
            className={`rounded-2xl shadow-md p-3 border min-h-[260px] ${obtenerColorGrupo(grupo)}`}
          >
            <div className="flex items-center justify-between mb-3">
              <h2 className="text-sm font-bold text-slate-800">
                {grupo.nombre}
              </h2>

              <span className="text-xs bg-slate-200 px-2 py-1 rounded-full">
                {grupo.personas.length}
              </span>
            </div>

            <div className="mb-3">
              {obtenerSubgrupos(grupo.personas.length).length > 0 && (
                <div className="flex flex-wrap gap-1 mb-3">
                  {obtenerSubgrupos(grupo.personas.length).map((subgrupo) => (
                    <div
                      key={subgrupo}
                      className="bg-white/70 border border-slate-300 rounded-full px-2 py-1 text-[10px] text-slate-700"
                    >
                      {subgrupo}
                    </div>
                  ))}
                </div>
              )}
            </div>

            <div className="space-y-2">
              {grupo.personas.map((persona) => (
                <div
                  key={persona.nombre}
                  draggable
                  onDragStart={() => iniciarDrag(persona, index)}
                  className="bg-sky-50 border border-sky-200 rounded-xl px-3 py-2 text-slate-700 shadow-sm cursor-grab active:cursor-grabbing hover:bg-sky-100 transition text-xs"
                >
                  <div className="font-medium">{persona.nombre}</div>

                  {persona.fechaJubilacion && (
                    <div className="text-[10px] text-slate-500 mt-1">
                      Jubilación: {persona.fechaJubilacion}
                    </div>
                  )}
                </div>
              ))}

              {grupo.personas.length === 0 && (
                <div className="border-2 border-dashed border-slate-200 rounded-xl p-4 text-center text-slate-400 text-xs">
                  Soltá personas aquí
                </div>
              )}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
