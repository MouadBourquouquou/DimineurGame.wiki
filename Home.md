# 📘 Wiki - Projet Démineur

Bienvenue dans le wiki du **projet Démineur** ! Cette page est dédiée à rassembler toutes les ressources que nous allons utiliser pour ce projet. Elle servira également de guide pour les étapes que nous avons suivies lors de l'implémentation du projet.


## 🧩 Aperçu

Jeu Démineur développé avec **Python** et **Pygame**. Il gère la génération de mines, les interactions utilisateur (clic, drapeau), et la logique de fin de jeu.

![un aperçu du jeu demineur](https://github.com/user-attachments/assets/3ea5e3f9-aa4a-4b30-9f27-a76fb34ac903)
---

## ⚙️ Stack Technique

| Outil       | Utilisation                        |
|-------------|------------------------------------|
| Python      | Langage principal                  |
| Pygame      | Interface graphique et événements  |
| Git / GitHub| Gestion de version et collaboration|

---


---

## 🔑 Composants Clés

- `Grille` : gère la grille, le premier clic, le drapeau, la révélation des cellules.
- `Cellule` : représente chaque case de la grille (révélée, avec drapeau...).
- `ChampDeMines` : gère la génération des mines aléatoires (hors première case).
- `compter_mines_voisines` : compte les mines voisines d'une cellule (dans les 8 directions).

À compléter ou modifier
---

## 👥 Contributions

| Membre                | Tâches principales                        |
|-----------------------|-------------------------------------------|
| Abdelghani Bensalih   | algorithme qui compte les mines voisines  d'une cellule|
| [À compléter]         | [Ajouter ici les membres et leurs rôles] |

---

## 📚 Ressources Utiles

- [📘 Documentation Pygame](https://www.pygame.org/docs/)
- [📂 Organisation d'un projet Pygame](https://realpython.com/pygame-a-primer/)
- [🔁 Guide GitHub Flow](https://youtu.be/RGOj5yH7evk?si=-Fn316r2SLl8kej4)
- [🎮 Tutoriels sur le Démineur](https://youtu.be/urOuEEuLvE8?si=tfzElT6-8LEhma7h)
 
**nous allons ajouter d'autres resources en focntions de l'avancement de la creation du projet**
---

## ▶️ Lancer le Projet

```bash
git clone https://github.com/votre-repo/minesweeper
cd minesweeper
pip install pygame
python main.py

