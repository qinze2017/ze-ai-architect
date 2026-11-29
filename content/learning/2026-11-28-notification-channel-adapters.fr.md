+++
title = "CorePilot Notify : adaptateurs de canaux et patron Stratégie"
date = 2026-11-28
draft = false
summary = "Découpler la logique de notification des fournisseurs."
tags = ["Design Patterns", "Notification", "Software Architecture"]
categories = ["Learning"]
showComments = true
+++

## Contexte

Le 28 novembre, le projet autonome CorePilot Notify a été planifié pour plusieurs applications. Cet exercice de conception ne constitue pas une implantation réelle.

## Concepts clés

Le patron Stratégie permet de choisir un comportement; un adaptateur traduit une interface fournisseur vers un contrat commun. L’injection de dépendances évite de coupler la logique métier aux SDK. Contrairement au cours Outbox, on étudie ici la frontière des canaux.

## Exemple Python

~~~python
from typing import Protocol
class Channel(Protocol):
    def send(self, message: str) -> str: ...
class FakeChannel:
    def send(self, message: str) -> str:
        return 'accepted:' + message
class Notify:
    def __init__(self, channels): self.channels = channels
    def send(self, channel, message): return self.channels[channel].send(message)
n = Notify({'test': FakeChannel()})
assert n.send('test', 'hello') == 'accepted:hello'
try: n.send('unknown', 'hello')
except KeyError: pass
else: raise AssertionError('unknown channel accepted')
~~~

## Pièges

Ne pas confondre acceptation et livraison; ne pas réessayer toutes les erreurs; éviter les champs propres aux fournisseurs dans la logique métier.

## Question d’entrevue senior

Comment ajouter un canal sans modifier l’API cliente, tout en représentant les capacités et les résultats propres à chaque canal? Répondre avant de consulter une solution.

## Exercice de 15 minutes

Ajouter un deuxième canal simulé et tester un canal inconnu ainsi qu’une erreur fournisseur, sans envoi réel.

## Résumé

Un contrat commun ne rend pas les canaux identiques. Le code vérifie seulement le routage et le rejet d’un canal inconnu.
