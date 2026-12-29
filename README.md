# 📊 Analyse Commerciale — Suivi des Ventes & Commandes Annulées (Power BI)

**Tableau de bord décisionnel interactif conçu sous Power BI pour piloter la performance commerciale sur l'année 2023, suivre l'évolution du chiffre d'affaires et analyser le taux d'annulation par produit et région.**

👉 **[📄 Consulter le rapport complet (PDF)](https://github.com/Ramuo224/Analyse-Ventes-PowerBI/blob/main/rapport_ventes.pdf)**  
📂 **[Télécharger le fichier source Power BI (.pbix)](https://github.com/Ramuo224/Analyse-Ventes-PowerBI/raw/refs/heads/main/rapport_ventes.pbix)**

---

## 💡 Fonctionnalités & Navigation Interactive

Le rapport intègre un **menu de navigation latéral personnalisé (via Signets / Bookmarks)** permettant de basculer instantanément entre les vues et d'appliquer des filtres prédéfinis :
* **Navigation par vue :** *Ventes* vs *Commandes Annulées*.
* **Filtres rapides par gamme :** *Produits Mobiles*, *Produits Bureautiques* ou *Tous les produits*.
* **Segments dynamiques :** Filtrage croisé par période (*Date commande*), *Statut commande* (*Delivered*, *Shipped*, *Cancelled*, *Pending*) et *Région* (*North*, *South*, *East*, *West*).

---

## 📈 Analyse détaillée des 2 pages du rapport

### 1. Page 1 : Suivi des ventes
* **Indicateurs clés (KPIs) :** **2,40 M€** de chiffre d'affaires total (`2M €` affichés), **500** commandes enregistrées, **3 109** unités vendues et un panier moyen de **4,80 K€**.
* **Visualisations & Insights :**
  * **Évolution temporelle (Graphique en courbes à double axe) :** Suivi mensuel simultané du chiffre d'affaires et des quantités vendues, mettant en évidence des pics d'activité en mars, juin et décembre.
  * **Répartition par catégorie (Anneau) :** Dominance de la catégorie **Electronics** (**1,49 M€**, soit **62,26 %**) face aux **Accessories** (**0,90 M€**, soit **37,74 %**).
  * **Performance régionale (Barres) :** La région **South** arrive en tête (**0,66 M€**), suivie de près par **West** (**0,64 M€**), **North** (**0,56 M€**) et **East** (**0,53 M€**).
  * **Détail opérationnel :** Tableau récapitulatif des commandes par client, date, montant, quantité et statut de livraison.

### 2. Page 2 : Suivi des commandes annulées
* **Indicateurs clés (KPIs) :** **245** commandes annulées sur l'année, représentant un manque à gagner de **550,14 K€** et un taux moyen d'annulation de **49 %**.
* **Visualisations & Insights :**
  * **Évolution des annulations :** Courbe à double axe comparant le volume et le pourcentage mensuel d'annulations (pic critique observé en novembre et décembre).
  * **Répartition par produit (Treemap) :** Visualisation hiérarchique des produits les plus touchés (*Tablet*, *Laptop*, *Monitor*, *Smartwatch*, *Smartphone*, *Headphones*, *Keyboard*, *Mouse*).
  * **Analyse régionale :** La région **South** présente le taux d'annulation le plus élevé (**56 %**), devant **East** (**53 %**), **West** (**48 %**) et **North** (**37 %**).
  * **Dynamique trimestrielle (Graphique en ruban / *Ribbon Chart*) :** Suivi de l'évolution du classement des produits annulés du Trimestre 1 au Trimestre 4.

---

## 🛠️ Compétences & Outils utilisés

* **Business Intelligence :** Microsoft Power BI Desktop & Power BI Service
* **Préparation des données (ETL) :** Power Query (nettoyage, typage, structuration des données)
* **Modélisation & Calculs :** Mesures calculées en **DAX** (chiffre d'affaires, commande moyenne, ratios d'annulation)
* **UX & Data Visualization :** Design en thème sombre (*Dark Mode*), boutons d'action avec **Signets (Bookmarks)**, graphiques à double axe, Treemap et Ribbon Chart.

---

© 2026 Oumar Keïta ([Ramuo224](https://github.com)) — Tous droits réservés.
Guide: Monsieur Sébastien Daviot


