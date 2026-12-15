# ArenaFlow — Agenda de Quadras

Sistema de agendamento para campos society, Fut7, vôlei e quadras de areia.

- Painel do dono: `index.html` (demonstração, PIN 1234)
- Página do cliente: `reservar.html`

Sem o `FIREBASE_CONFIG` preenchido nos dois arquivos, o sistema roda em modo demonstração e salva os dados apenas no navegador. Com o Firebase configurado e as regras do Firestore aplicadas, a agenda sincroniza entre aparelhos e o link do cliente funciona de verdade.
