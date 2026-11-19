**[🏠 Accueil](Home)**

**📖 Utilisateur**
- [Installation](Installation)
- [Application](Application)
- [Extension GNOME](Extension-GNOME)
- [Design de l'app](Design-de-l-app)

**🔧 Matériel**
- [Stealth 14 A1VGG](Materiel-Stealth-14-A1VGG)
- [Carte EC](Carte-EC)
- [Sécurité ventilateurs](Securite-ventilateurs)
- [Interface sysfs](Interface-sysfs-courbes)
- [GPU & télémétrie](Alimentation-GPU-et-telemetrie)

**🏗️ Architecture**
- [Vue d'ensemble](Architecture)
- [API D-Bus](API-D-Bus)
- [ADR](ADR)
  - [0001 — Monorepo Rust (workspace Cargo)](ADR-0001)
  - [0002 — Accès EC via un fork de `msi-ec`, jamais de reflash](ADR-0002)
  - [0003 — IPC D-Bus (zbus) + polkit](ADR-0003)
  - [0004 — Extension GNOME en GJS, minimale](ADR-0004)
  - [0005 — Presse-papiers : tmpfs pour la session, SQLite pour les épinglés](ADR-0005)
  - [0006 — Courbe ventilo exponentielle échantillonnée + planchers](ADR-0006)
  - [0007 — CI locale au lieu de GitHub Actions](ADR-0007)
  - [0008 — dGPU : retrait PCI sans kill, télémétrie NVML conditionnée à l'état](ADR-0008)
  - [0009 — Courbe par paliers, et fonctionnement du daemon (secteur, veille, réglages, watchdog)](ADR-0009)
  - [0010 — Pilotage hybride du ventilo CPU](ADR-0010)
  - [0011 — App GTK : D-Bus sur un thread tokio, style « Liquid Glass » sans sous-classe, rendu hors dGPU](ADR-0011)
  - [0012 — Profils de ventilation (Silencieux, Auto, Équilibré, Turbo, Personnalisé)](ADR-0012)
  - [0013 — Courbe à paliers du ventilo CPU (autant de paliers que souhaité)](ADR-0013)
  - [0014 — Limites de puissance CPU (RAPL PL1 / PL2) par profil](ADR-0014)
  - [0015 — S4 ignore les rafales PL2, Cooler Boost se coupe tout seul](ADR-0015)
  - [0016 — Bibliothèque de courbes : autant de courbes nommées que souhaité](ADR-0016)

**👩‍💻 Développement**
- [Environnement de dev](Environnement-de-dev)
- [Workflow git](Workflow-git)

**🎯 Produit**
- [Roadmap](Roadmap)
- [Checklist de release](Checklist-de-release)
