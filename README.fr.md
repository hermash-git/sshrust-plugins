[English](README.md) · **Français**

# Plugins officiels de SSHRUST

La liste des plugins officiels de [SSHRUST](https://github.com/hermash-git/SSHrust) :
`official.toml`, signée par la clé « plugins » de SSHRUST (`53C54BDDA676E364`, distincte de celle
des mises à jour de l'app) et publiée comme dernière release de ce dépôt.

Un plugin est **officiel** seulement si son dépôt est dans cette liste **et** si sa release est
signée par cette même clé « plugins ». SSHRUST affiche alors une pastille verte « Plugin officiel »
et réserve son id. Tous les autres plugins sont affichés non officiels.

## Modifier la liste

1. Modifier `official.toml` : ajouter un `[[plugin]]` (`id`, `repo`) ou retirer une version avec
   un `[[revoked]]` (`id`, `version`).
2. **Augmenter `serial`** : SSHRUST refuse une liste plus ancienne que celle qu'il a gardée, pour
   qu'une vieille liste ne remette jamais une version retirée.
3. Pousser sur `main` : le workflow signe les fichiers et publie la release `list-<serial>`.

`catalog.toml` donne le nom et la description (français et anglais) de chaque plugin officiel dans
la page Plugins, où il s’installe en un clic (SSHRUST 0.4.1 et suivantes). Il est signé par la
même clé et publié dans la même release ; le modifier demande aussi un `serial` plus haut.

Le workflow demande le secret `MINISIGN_SECRET_KEY` (la clé secrète « plugins », jamais commitée).
Écrire et publier un plugin : [docs/plugins.fr.md](https://github.com/hermash-git/SSHrust/blob/main/docs/plugins.fr.md).
