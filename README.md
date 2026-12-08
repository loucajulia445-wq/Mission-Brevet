# Fiches Brevet IA

Application de révision du brevet : fiches au feutre, dictée, exercices, flashcards, tableau de bord.

## Déployer sur Vercel
1. Mets ce dossier sur GitHub.
2. Sur vercel.com : Add New > Project > importe le dépôt.
3. Settings > Environment Variables : ajoute `ANTHROPIC_API_KEY` (clé créée sur console.anthropic.com).
   Optionnel : `CLAUDE_MODEL` (par défaut `claude-sonnet-5-5`).
4. Deploy.

Chaque génération consomme du crédit API : active la protection par mot de passe du projet si tu partages le lien.
