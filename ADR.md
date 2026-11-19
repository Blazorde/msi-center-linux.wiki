# Décisions d'architecture (ADR)

Une décision structurante = un fichier `NNNN-titre.md`, à partir de [`0000-template.md`](ADR-template).
Un ADR accepté n'est pas modifié : on en crée un nouveau qui le remplace (`Superseded by`).

| # | Décision | Statut |
|---|---|---|
| [0001](ADR-0001) | Monorepo Rust (workspace Cargo) | Accepté |
| [0002](ADR-0002) | Accès EC via un fork de `msi-ec`, jamais de reflash | Accepté |
| [0003](ADR-0003) | IPC D-Bus (zbus) + polkit | Accepté |
| [0004](ADR-0004) | Extension GNOME en GJS, minimale | Accepté |
| [0005](ADR-0005) | Presse-papiers : tmpfs pour la session, SQLite pour les épinglés | Accepté |
| [0006](ADR-0006) | Courbe ventilo exponentielle échantillonnée + planchers | Accepté |
| [0007](ADR-0007) | CI locale (hooks + `scripts/ci.sh`) au lieu de GitHub Actions | Accepté |
| [0008](ADR-0008) | dGPU : retrait PCI sans kill, NVML seulement si le dGPU est actif | Proposé |
| [0009](ADR-0009) | Courbe EC par paliers ; daemon : secteur par sondage, veille via logind, `state.toml`, watchdog | Proposé |
| [0010](ADR-0010) | Ventilo CPU hybride : seuils d'usine, paliers bas modulés en direct par le daemon | Proposé |
| [0011](ADR-0011) | App GTK : D-Bus sur un thread tokio, verre dépoli simulé sans sous-classe, rendu hors dGPU | Proposé |
| [0012](ADR-0012) | Profils de ventilation : Auto persisté, choix retenu par profil, `SetFanCurve` = Personnalisé | Proposé |
| [0013](ADR-0013) | Courbe à paliers du ventilo CPU : autant de paliers que souhaité, retombée propre à chaque palier, piloté en direct | Proposé |
| [0014](ADR-0014) | Limites de puissance CPU (RAPL PL1/PL2) par profil, jamais au-dessus du firmware | Proposé |
| [0016](ADR-0016) | Bibliothèque de courbes : autant de courbes nommées que souhaité, appliquées en Personnalisé | Accepté |
| [0015](ADR-0015) | S4 ignore les rafales PL2 (10 s à ≥ 95 °C ou 2 lectures à ≥ 100 °C), Cooler Boost non forcé coupé après 30 s sous 75 °C | Accepté |
