# ArenaFlow — Agenda de Quadras

Sistema de agendamento para campos society, Fut7, vôlei e quadras de areia.

- Painel do dono: https://arenaflow-agenda.vercel.app/ (login por e-mail e senha, só do dono)
- Página do cliente: https://arenaflow-agenda.vercel.app/reservar.html

Sincronizado via Firebase (projeto `arenaflow-agenda`, Firestore em São Paulo): a reserva feita na página do cliente cai direto na agenda do painel, em qualquer aparelho. As regras de segurança estão em `firestore.rules`.
