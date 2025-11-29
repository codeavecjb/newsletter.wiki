<img width="3552" height="1184" alt="Gemini_Generated_Image_6jpbic6jpbic6jpb" src="https://github.com/user-attachments/assets/099e66e4-c610-4c7c-a5f4-8b877847801f" />

# Construire plutôt que subir : comment j’ai remplacé Ghost par une Smart Stack à 0 €

Dans la première édition de ma newsletter, je partageais un constat personnel :  
**Le jour où j’ai compris que le plus important en Data… ce n’était pas la Data.**

On y parlait de valeur métier et de mindset. Une fois ce cap franchi, il faut passer à l'action et incarner le troisième pilier de ma devise : **CONSTRUIRE**.

Ce week-end, j'ai lancé la nouvelle version de mon site qui héberge cette newsletter.  
Une évidence s'imposait : la solution de facilité s'appelait Ghost. C’est un standard, c’est beau… mais cela pose un vrai dilemme :

- Payer le prix fort (environ 20 €/mois, soit 240 € par an) pour la version managée.  
- Ou l’héberger soi-même, au prix d’une configuration complexe et d’une maintenance souvent pénible.
<img width="1536" height="1024" alt="ChatGPT Image 24 nov  2025, 09_51_49" src="https://github.com/user-attachments/assets/eeb800a2-b044-4952-a5fa-7a9c96e2a0a4" />

Mon objectif était clair : **un système 100 % fiable, sans surveillance quotidienne**.

Je regardais mon VPS (5 €/mois pour toutes mes applications) et je me suis dit :  
**On peut faire plus robuste, plus simple et moins cher.**
<img width="1024" height="1024" alt="ChatGPT Image 24 nov  2025, 09_51_32" src="https://github.com/user-attachments/assets/6e1d481a-904d-4436-96a6-b29703dfdbfe" />
---

# De la maintenance à l’automatisation

Plutôt que de subir la complexité d’un CMS à maintenir, j’ai pensé comme un architecte.  
J’ai assemblé une **Smart Stack** modulaire qui tourne toute seule.

Voici comment j’ai remplacé Ghost sans dépenser un euro de plus.

---

# 1. Architecture et Frontend : Google IDX + Firebase

J’ai développé et déployé le site sur l’infrastructure Google.

**Le gain :**  
Un hébergement mondial, solide, performant, sans frisson à chaque mise à jour de sécurité.

---

# 2. Le cerveau du système : n8n

Installé sur mon VPS, c’est la pièce maîtresse.  
Plutôt que d’empiler des plugins potentiellement fragiles, j’utilise n8n pour orchestrer toute la logique.

**Le gain :**  
Un nouvel article ? Un nouvel abonné ?  
n8n exécute tout automatiquement.  
**Set and Forget.** On configure une fois, et ça tourne.

---

# 3. La voix : Brevo

Pour l’envoi des newsletters, j’utilise l’API de Brevo.

**Le gain :**  
Je délègue la complexité de l’envoi d’emails à une plateforme dont c’est le métier, sans m’occuper du reste.

---

# Le verdict : la victoire du FinOps

En refusant la solution de facilité, j’ai gagné sur les deux tableaux.

**Option standard : Ghost Pro**  
- Environ 240 € par an  
- Forte dépendance

**Mon option : Stack personnalisée**  
- Surcoût : 0 € (tout tourne dans mon VPS existant)  
- Tranquillité d’esprit totale

---

# La leçon pour la Data et l’IA

Si je partage cette expérience, c’est parce qu’elle illustre parfaitement un principe fondamental en Data.

On pense souvent qu’il faut acheter des outils coûteux pour être tranquille.  
Mais une architecture bien pensée, qui connecte intelligemment des briques robustes (comme n8n ou le cloud), offre souvent **plus de stabilité pour une fraction du prix**.

**Savoir construire ses propres briques, c’est gagner en liberté et en sérénité.**

---

**PS :** Si tu veux toi aussi construire un système stable sans exploser ton budget en abonnements comme ce site , 👉 [contacte-moi](https://tally.so/r/mV2qRa). Je serai ravi de t'expliquer comment connecter ces briques entre elles.
