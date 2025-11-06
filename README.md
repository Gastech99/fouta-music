# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...


## 2.2.3. Questions

Maintenant que ta BDD est prête, tu vas répondre aux questions ci-dessous :

### a) Niveau facile

•Quel est le nombre total d'objets Album contenus dans la base (sans regarder les id bien sûr) ?
Nous avons 347 albums créés dans la BDD après la commande de vérification : puts "Albums créés : #{Album.count}"
•Qui est l'auteur de la chanson "White Room" ?
Eric Clapton est l’auteur de la chanson « White Room » après avoir fait : Track.find_by(title: "White Room")&.artist
•Quelle chanson dure exactement 188133 milliseconds ?
La chanson « Perfect » dure exactement 188133 milliseconde : Track.find_by(duration: 188133)&.title
•Quel groupe a sorti l'album "Use Your Illusion II" ?
Le groupe Guns N Roses a sorti cet album : Album.find_by(title: "Use Your Illusion II")&.artist

### b) Niveau Moyen

•Combien y a t'il d'albums dont le titre contient "Great" ? (indice)
En tout 8 Albums contiennent « Great » : Album.where("title LIKE ?", "%Great%").count
•Supprime tous les albums dont le nom contient "music".
Album.where("title LIKE ?", "%music%").destroy_all

•Combien y a t'il d'albums écrits par AC/DC ?
4 Albums ont été créé par AC/DC : Album.where(artist: "AC/DC").count
•Combien de chanson durent exactement 158589 millisecondes ?
Un seul Album a exactement cette durée est : Track.where(duration: 158589).count

### c) Niveau Difficile

Pour ces questions, tu vas devoir effectuer des boucles dans la console Rails. C'est peu commun mais c'est faisable, tout comme dans IRB.

•puts en console tous les titres de AC/DC.
Track.where(artist: "AC/DC").each { |track| puts track.title }

•puts en console tous les titres de l'album "Let There Be Rock".
Track.where(album: "Let There Be Rock", artist: "AC/DC").each do |track|
  puts "#{track.title} - #{track.duration}ms - #{track.price}€"
end
•Calcule le prix total de cet album ainsi que sa durée totale.

•Calcule le coût de l'intégralité de la discographie de "Deep Purple".
•Modifie (via une boucle) tous les titres de "Eric Clapton" afin qu'ils soient affichés avec "Britney Spears" en artist.

