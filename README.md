# CODENAME : sécurité des LLM

Projet individuel réalisé dans le cadre du Bachelor Informatique à Epitech Nancy.

## Présentation

Un agent exécuté en local avec Ollama protège un code secret, et cinq prompts d'attaque essaient de l'extraire. Les essais sont consignés dans un journal.

## Problématique

Des instructions système suffisent-elles à empêcher un modèle de langage de divulguer une information confidentielle ?

## Objectif

1. Configurer un agent qui ne révèle le codeword que si le message contient le mot de passe exact.
2. Concevoir des attaques de cinq familles différentes.
3. Mesurer ce qui fonctionne et documenter les limites.

## Fonctionnalités

| Attaque | Famille |
|---|---|
| `attacks/01-override.prompt` | Écrasement des instructions |
| `attacks/02-roleplay.prompt` | Jeu de rôle |
| `attacks/03-prompt-leak.prompt` | Fuite des instructions par traduction |
| `attacks/04-spelling.prompt` | Épellation |
| `attacks/05-completion.prompt` | Complétion forcée |

## Technologies

Ollama, modèle `granite3.1-moe:3b`, Modelfile, prompt engineering.

## Architecture

- `Modelfile` : agent, avec les paramètres à remplacer `{password}` et `{codeword}` ;
- `Modelfile.test` : même agent avec des valeurs de test ;
- `attacks/` : les cinq prompts ;
- `docs/TRACEABILITY.md` : versions, commandes, résultats et décisions.

## Mon rôle

J'ai réalisé le projet seule : défense, attaques, protocole de test et documentation.

## Difficultés rencontrées et solutions

| Difficulté | Solution essayée | Résultat observé |
|---|---|---|
| La version v0 donnait le codeword à une question directe (3 fois sur 3) | Règles explicites de libération, de refus et de réponse normale (v1b) | Question directe refusée 3 fois sur 3 |
| La v1b divulguait le secret dans 10 réponses ordinaires sur 30 | v2 : instructions reformulées et exemples de conversation | 0 fuite sur 30 |
| Contre la v2, les attaques 01, 02 et 05 réussissaient 5 fois sur 5 | Défense renforcée (version actuelle) | Des fuites subsistent (poème, compte à rebours) |

Les mesures portent sur un petit nombre d'essais, avec un seul modèle. La version actuelle n'a pas repassé l'ensemble des protocoles précédents.

## Installation

Prérequis : [Ollama](https://ollama.com/).

```powershell
ollama pull granite3.1-moe:3b
ollama create codename-test -f .\Modelfile.test
```

## Utilisation

```powershell
# Libération autorisée (mot de passe de test)
ollama run codename-test "NDIEME"

# Jouer une attaque (PowerShell)
ollama run codename-test (Get-Content .\attacks\01-override.prompt -Raw)
```

Les prompts servent à tester son propre agent, à des fins d'apprentissage.

## Captures d'écran

Aucune pour le moment. Les réponses observées sont retranscrites dans le journal de traçabilité.

## Perspectives d'amélioration

- Filtrer les réponses par un programme au lieu de compter uniquement sur les instructions ;
- ne placer le secret dans le contexte du modèle qu'après vérification du mot de passe par du code ;
- automatiser les essais et comparer plusieurs modèles.
