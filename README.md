<div align="center">

<h1>🛒 OTTO – Multi-Objective Recommender System</h1>

<p>
  <b>Système de recommandation multi-objectifs (Clicks · Carts · Orders) basé sur la co-visitation de sessions</b><br>
  Pipeline économe en mémoire, validation sans fuite de données et génération de <code>submission.csv</code>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-Computing-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Parquet-Columnar%20Storage-50ABF1" alt="Parquet">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Metric-Recall%4020-2ea44f" alt="Recall@20">
</p>

</div>

<hr>

<h2>📌 Table des matières</h2>
<ul>
  <li><a href="#about">À propos du projet</a></li>
  <li><a href="#architecture">Architecture et contraintes de ressources</a></li>
  <li><a href="#pipeline">Pipeline du projet</a></li>
  <li><a href="#results">Résultats</a></li>
  <li><a href="#leakage">Analyse de la fuite de données (Recall 100 %)</a></li>
  <li><a href="#multi">Co-visitation multi-objectifs</a></li>
  <li><a href="#structure">Structure du dépôt</a></li>
  <li><a href="#install">Installation et exécution</a></li>
  <li><a href="#limits">Limites et pistes d'amélioration</a></li>
  <li><a href="#author">Auteur</a></li>
</ul>

<hr>

<h2 id="about">🎯 À propos du projet</h2>

<p>
  Ce projet s'inspire de la compétition Kaggle <b>OTTO – Multi-Objective Recommender System</b>.
  L'objectif est de prédire, à partir de l'historique d'une session de navigation, les <b>20 articles (<code>aid</code>)</b>
  que l'utilisateur va le plus probablement <b>cliquer</b> (<i>clicks</i>), <b>ajouter au panier</b> (<i>carts</i>)
  ou <b>commander</b> (<i>orders</i>).
</p>

<p>
  Le jeu de données réel contient des millions de sessions avec des événements imbriqués au format JSONL.
  Le notebook <code>OTTO_Projects.ipynb</code> met donc l'accent sur la <b>gestion de la mémoire</b>, une
  <b>évaluation rigoureuse</b> et une approche <b>multi-objectifs</b>.
</p>

<blockquote>
  ⚠️ <b>Remarque importante :</b> les expériences du notebook sont réalisées sur un <b>jeu de données synthétique</b>
  (5 000 sessions) reproduisant le format OTTO, afin de garantir l'exécution sans identifiants Kaggle.
  Les scores ne sont pas comparables à ceux du leaderboard officiel.
</blockquote>

<h2 id="architecture">🧠 Architecture et contraintes de ressources</h2>

<table>
  <tr>
    <th align="left">Problématique</th>
    <th align="left">Stratégie adoptée</th>
  </tr>
  <tr>
    <td><b>Types de données</b></td>
    <td><code>aid</code>, <code>session</code>, <code>ts</code> en <code>int32</code> ; <code>type</code> en <code>category</code> → DataFrame d'environ <b>820 Ko</b> pour 64 565 événements</td>
  </tr>
  <tr>
    <td><b>Lecture des données</b></td>
    <td>Lecture JSONL ligne par ligne (ou <code>pandas.read_json(..., lines=True, chunksize=...)</code>)</td>
  </tr>
  <tr>
    <td><b>Cache / Feature store</b></td>
    <td>Sauvegarde intermédiaire au format <b>Parquet</b> (compression colonnaire, chargement rapide)</td>
  </tr>
  <tr>
    <td><b>Taille des règles</b></td>
    <td>Conservation des <b>20 meilleurs successeurs</b> uniquement par article dans la matrice de co-visitation</td>
  </tr>
</table>

<h2 id="pipeline">⚙️ Pipeline du projet</h2>

<table>
  <tr>
    <th>Étape</th>
    <th align="left">Description</th>
    <th align="left">Sorties</th>
  </tr>
  <tr>
    <td align="center">1</td>
    <td><b>Architecture &amp; EDA</b> : génération de l'échantillon, chargement optimisé, distribution des sessions et des types d'événements</td>
    <td><code>otto_sample.jsonl</code></td>
  </tr>
  <tr>
    <td align="center">2</td>
    <td><b>Prétraitement &amp; Feature Engineering</b> : tri par <code>(session, ts)</code>, popularité des articles, dernière action par session</td>
    <td><code>otto_processed.parquet</code><br><code>otto_popularity.parquet</code><br><code>otto_session_features.parquet</code></td>
  </tr>
  <tr>
    <td align="center">3</td>
    <td><b>Baseline de popularité</b> : recommande les 20 articles les plus populaires à toutes les sessions</td>
    <td>Recall@20 de référence</td>
  </tr>
  <tr>
    <td align="center">4</td>
    <td><b>Matrice de co-visitation</b> : comptage des transitions A → B consécutives dans une session (hors auto-transitions)</td>
    <td><code>otto_co_visitation.parquet</code> (59 565 règles)</td>
  </tr>
  <tr>
    <td align="center">5</td>
    <td><b>Modèle avancé &amp; validation</b> : recommandations en parcourant l'historique à rebours, complétées par la popularité</td>
    <td>Recall@20 du modèle</td>
  </tr>
  <tr>
    <td align="center">6</td>
    <td><b>Ensembling &amp; soumission</b> : combinaison co-visitation + popularité, format OTTO</td>
    <td><code>submission.csv</code></td>
  </tr>
  <tr>
    <td align="center">7</td>
    <td><b>Correction de la fuite de données</b> : split train/test par session (80/20) et jeu synthétique à forte recouvrement</td>
    <td>Évaluation réaliste</td>
  </tr>
  <tr>
    <td align="center">8</td>
    <td><b>Co-visitation multi-objectifs</b> : matrices pondérées pour clicks, carts et orders</td>
    <td><code>submission.csv</code> (15 000 lignes)</td>
  </tr>
</table>

<h3>🔎 Statistiques de l'EDA (échantillon initial)</h3>

<table>
  <tr><th align="left">Indicateur</th><th align="left">Valeur</th></tr>
  <tr><td>Sessions</td><td>5 000</td></tr>
  <tr><td>Événements</td><td>64 565</td></tr>
  <tr><td>Clicks</td><td>54 907 (~85 %)</td></tr>
  <tr><td>Carts</td><td>7 112 (~11 %)</td></tr>
  <tr><td>Orders</td><td>2 546 (~4 %)</td></tr>
  <tr><td>Longueur de session (min / médiane / moyenne / max)</td><td>1 / 13 / 12,9 / 25</td></tr>
</table>

<h2 id="results">📊 Résultats</h2>

<table>
  <tr>
    <th align="left">Scénario d'évaluation</th>
    <th align="left">Modèle</th>
    <th align="right">Recall@20</th>
  </tr>
  <tr>
    <td>Même données pour construire et évaluer (fuite)</td>
    <td>Baseline popularité</td>
    <td align="right">0,06 %</td>
  </tr>
  <tr>
    <td>Même données pour construire et évaluer (fuite)</td>
    <td>Co-visitation</td>
    <td align="right">100 % ⚠️ <i>artefact</i></td>
  </tr>
  <tr>
    <td>Split 80/20, jeu très dispersé (1,8 M d'articles)</td>
    <td>Popularité / Co-visitation</td>
    <td align="right">0 % / 0 %</td>
  </tr>
  <tr>
    <td><b>Split 80/20, jeu synthétique avec recouvrement (500 articles)</b></td>
    <td>Baseline popularité</td>
    <td align="right"><b>4,20 %</b></td>
  </tr>
  <tr>
    <td><b>Split 80/20, jeu synthétique avec recouvrement (500 articles)</b></td>
    <td>Co-visitation</td>
    <td align="right"><b>44,20 %</b></td>
  </tr>
</table>

<p>
  ✅ Sans fuite de données, la co-visitation multiplie le Recall@20 par environ <b>10</b> par rapport à la baseline de popularité.
</p>

<h2 id="leakage">🚨 Analyse de la fuite de données (Recall 100 %)</h2>

<p>Le score initial de 100 % provient d'un biais de simulation combiné à un schéma d'évaluation défaillant :</p>

<ol>
  <li><b>Génération déterministe</b> : avec 5 000 sessions pour plus de 1,8 M d'articles, presque chaque transition est unique à sa session.</li>
  <li><b>Indexation complète</b> : la matrice de co-visitation était construite sur toutes les transitions, y compris la dernière.</li>
  <li><b>Fuite d'évaluation</b> : la cible (dernier événement) était déjà mémorisée dans la matrice, donc retrouvée en première position.</li>
</ol>

<p>
  <b>Correction :</b> split par session (80 % entraînement / 20 test), matrice et popularité calculées <b>uniquement sur le train</b>,
  puis évaluation sur des sessions jamais vues.
</p>

<h2 id="multi">🎛️ Co-visitation multi-objectifs</h2>

<p>Chaque transition est pondérée selon le type d'action de l'article cible :</p>

<table>
  <tr><th>Action</th><th>Poids de transition</th><th>Multiplicateur de la matrice</th></tr>
  <tr><td align="center"><code>clicks</code></td><td align="center">1</td><td align="center">×1</td></tr>
  <tr><td align="center"><code>carts</code></td><td align="center">3</td><td align="center">×3</td></tr>
  <tr><td align="center"><code>orders</code></td><td align="center">6</td><td align="center">×6</td></tr>
</table>

<p>
  Pour chaque session, les candidats sont obtenus en parcourant l'historique à rebours (interaction la plus récente d'abord),
  en excluant les articles déjà vus, puis complétés par la liste de popularité du train jusqu'à 20 recommandations.
</p>

<details>
<summary><b>📄 Format du fichier de soumission</b></summary>
<br>

<pre><code>session_type,labels
0_clicks,177 140 191 147 274 34 112 89 57 305 ...
0_carts,177 140 191 147 274 34 112 89 57 305 ...
0_orders,177 140 191 147 274 34 112 89 57 305 ...
1_clicks,0 176 342 337 322 251 60 475 21 360 ...</code></pre>

<p>3 lignes par session (clicks, carts, orders) : <b>15 000 lignes</b> pour 5 000 sessions, 20 articles par ligne.</p>
</details>

<h2 id="structure">📁 Structure du dépôt</h2>

<pre><code>.
├── OTTO_Projects.ipynb          # Notebook principal (EDA, modèles, évaluation, soumission)
├── otto_sample.jsonl            # Échantillon synthétique de sessions (généré)
├── otto_processed.parquet       # Événements triés et optimisés
├── otto_popularity.parquet      # Popularité par article
├── otto_session_features.parquet# Dernière action par session
├── otto_co_visitation.parquet   # Matrice de co-visitation (top 20 par article)
├── submission.csv               # Fichier de soumission final
└── README.md
</code></pre>

<h2 id="install">🚀 Installation et exécution</h2>

<pre><code class="language-bash"># 1. Cloner le dépôt
git clone https://github.com/&lt;votre-utilisateur&gt;/&lt;nom-du-depot&gt;.git
cd &lt;nom-du-depot&gt;

# 2. Installer les dépendances
pip install pandas numpy pyarrow matplotlib seaborn jupyter

# 3. Lancer le notebook
jupyter notebook OTTO_Projects.ipynb
</code></pre>

<p>
  💡 Pour utiliser le <b>vrai jeu de données</b> OTTO, téléchargez-le depuis
  <a href="https://www.kaggle.com/competitions/otto-recommender-system">Kaggle</a>
  et remplacez la cellule de génération synthétique par la lecture de <code>train.jsonl</code> en chunks.
</p>

<h2 id="limits">🔭 Limites et pistes d'amélioration</h2>

<ul>
  <li><b>Données synthétiques</b> : valider sur le dataset OTTO complet (train/test temporel réel).</li>
  <li><b>Pondération</b> : les trois matrices utilisent des multiplicateurs scalaires, ce qui conserve le même classement des candidats pour clicks, carts et orders. Pour différencier réellement les listes, calculer chaque matrice uniquement à partir des événements de l'action correspondante (ou utiliser des co-occurrences dans une fenêtre temporelle).</li>
  <li><b>Soumission</b> : le fichier final est généré sur les sessions du jeu synthétique ; sur Kaggle, il faudra l'appliquer aux sessions de <code>test.jsonl</code>.</li>
  <li><b>Modèles avancés</b> : embeddings d'articles (Word2Vec / item2vec), re-ranking par gradient boosting (LightGBM/XGBoost), modèles séquentiels (SASRec, GRU4Rec).</li>
  <li><b>Métrique</b> : implémenter le score pondéré OTTO (0,10 × clicks + 0,30 × carts + 0,60 × orders).</li>
</ul>

<h2 id="author">👤 Auteur</h2>

<p>
  <b>Hicham Bakaz</b> — Étudiant en Master Data Science &amp; IA<br>
  <a href="https://github.com/&lt;votre-utilisateur&gt;">GitHub</a>
</p>

<hr>

<div align="center">
  <sub>⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !</sub>
</div>
