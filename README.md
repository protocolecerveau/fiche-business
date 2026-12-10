# Fiche business : la skill Claude qui présente ton business à ton IA

Une skill gratuite, en français, pour Claude. En 6 questions, elle écrit ta fiche business : ton activité, ton offre avec tes vrais prix, tes clients, ta façon de parler. Claude la relit avant chaque réponse. Tu arrêtes de tout lui réexpliquer.

Pour les entrepreneurs : e-commerce, marketing digital, création de contenu, développement, coaching et formation.

## Ce que tu obtiens
Une page courte, en fichier `fiche-business.md`. Exemple complet : [exemples/atelier-cire.md](exemples/atelier-cire.md).

```
# Ma fiche business : Atelier Cire

## Mon offre et mes prix
- Coffret de 3 bougies : 38,90 €
- Livraison offerte dès 50 €

## Mes règles
- Utilise mes vrais prix, tels qu'ils sont écrits ici. N'en invente jamais.
```

## L'installer

**Claude (app ou claude.ai, offres Pro et plus)**
1. Télécharge [fiche-business.zip](https://github.com/protocolecerveau/fiche-business/releases/latest/download/fiche-business.zip).
2. Dans Claude : Réglages, Capacités, Skills, « Importer une skill », et choisis le zip.
3. Écris : « crée ma fiche business ».

**Claude Code**
```bash
git clone https://github.com/protocolecerveau/fiche-business /tmp/fiche-business
cp -R /tmp/fiche-business/skills/fiche-business ~/.claude/skills/
```
Puis dans Claude Code : « crée ma fiche business ».

**Sans skill** : l'outil en ligne fait la même fiche dans ton navigateur, sans compte : [protocolecerveau.com/outils/fiche-business-ia](https://protocolecerveau.com/outils/fiche-business-ia/?src=github-fiche-business).

## Ce que la skill ne fait jamais
- Inventer une info : chaque ligne vient de tes réponses.
- Envoyer tes réponses ailleurs : tout reste dans ta conversation et sur ton ordinateur.
- Modifier ton `CLAUDE.md` sans te le demander.

## Et après ?
La fiche est une photo de ton business aujourd'hui. Elle ne grandit pas avec tes conversations. Un cerveau IA, lui, range ce que vous faites ensemble et le relit avant chaque réponse : c'est le [Protocole Cerveau](https://protocolecerveau.com/?src=github-fiche-business).

## Licence
MIT. Tu peux l'utiliser, la modifier et la partager librement.

---

**In English** : a free Claude skill that interviews a French-speaking business owner in 6 questions and writes a one-page business profile (offer, real prices, customers, tone) that Claude rereads before every answer. Install the `skills/fiche-business` folder in `~/.claude/skills/`, or upload the release zip in Claude, then ask « crée ma fiche business ».
