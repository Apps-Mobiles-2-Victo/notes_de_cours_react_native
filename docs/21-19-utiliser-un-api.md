# 18. Utiliser un API

## 18.1 Utiliser fetch avec React Native

L'utilisation de [fetch avec React Native](https://reactnative.dev/docs/network) est très semblable à l'utilisation que l'on en fait en React ou même en JavaScript pur.

## Syntaxe avec async/await


Il s'agit d'un simple sucre syntaxique par-dessus les promesses (*.then()*), qui a l'avantage d'être plus concis.

Si un appel d'API est utilisé dans une fonction, cette fonction doit être asynchrone.

De plus, il faut entourer le fetch d'un try... catch pour récupérer les erreurs potentielles.

```js title="React Native"
const appelerApi = async () => {  
  try {  
    const response = await fetch(url);  
    if (!response.ok) {  
        throw new Error(`Erreur API : ${response.status} ${response.statusText}`);  
    }  
    const result = await response.json();  
    //console.log(result)  
    // faire quelque chose avec les informations générées  
  } catch (error) {  
    //console.error(error)  
    // réagir en cas d'erreur  
  } finally {  
    // instructions à faire quand l'appel est terminé ou quand l'appel a échoué  
  }  
 };
```

Pour afficher les données reçues dans un composant React Native, on peut définir leur type, les enregistrer dans l'état avec `useState`, puis les afficher dans un `<Text>`. Ici, on suppose que l'API retourne un objet JSON avec une propriété `message` de type chaîne de caractères. Le type TypeScript décrit cette structure attendue; il ne valide pas les données reçues à l'exécution.

```tsx title="React Native"
type DonneesApi = {
  message: string;
};

const [donnees, setDonnees] = useState<DonneesApi | null>(null);

// Dans appelerApi, après response.json() :
const result: DonneesApi = await response.json();
setDonnees(result);

// Dans le JSX du composant :
return (
  <View>
    <Text>{donnees?.message ?? 'Aucune donnée chargée'}</Text>
  </View>
);
```

## Appel de type POST, avec en-tête et corps

Voici un rappel sur la façon d'effectuer une requête de type POST.

J'ai également inclus la technique pour fournir des informations d'en-tête à la requête de même que des informations passées dans le corps.

```js title="JavaScript"
const appelerApi = async () => {  
  try {  
    const response = await fetch(url, {  
      method: 'POST',  
      headers: {  
        'Authorization': ...,  
        'Content-Type': 'application/json',  
      },  
      body: JSON.stringify({  
        ...  
      }),  
    });  
    ...

 

    const result = await response.json();  
    ...   // même chose qu'avec une requête GET  
  }  
};
```

## Erreur « TypeError: Network request failed »

Si, sur l'émulateur, vous obtenez l'erreur « TypeError: Network request failed » quand l'application tente d'effectuer la requête API, ceci peut être dû à un problème d'initialisation de l'émulateur.

![Network Request Failed](assets/21-19-utiliser-un-api-55.png)

Une solution consiste à refermer l'émulateur, refermer la fenêtre Metro avec Ctrl + C puis à relancer l'application.

## 18.2 API qui génère des images

Le type d'information retournée par les API qui génèrent des images dépend de la façon dont chaque API est programmée.

Si l'API génère du JSON, son utilisation se fera de la même façon que pour toute autre API.

Mais souvent, les API d'images génèrent directement une image. De façon plus précise, ces API effectuent une redirection pour retourner une image.

La solution la plus simple pour utiliser un tel API est de placer l'URL directement dans une balise &lt;Image&gt;.

```tsx title="React Native"
<Image source={{uri: `https://api.dicebear.com/9.x/personas/png?seed=${seed}`}} style={mesStyles.image} />
```

Si vous tenez à passer par un appel fetch, il faut utiliser response.url (notez l'absence de parenthèses) afin de récupérer l'URL finale.

Il s'agit souvent de l'URL utilisé pour réaliser le fetch mais parfois, il pourrait avoir été modifié par des redirections.

```js title="React Native"
const appelerApi = async () => {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Erreur API : ${response.status} ${response.statusText}`);
    }
    const result = response.url;
    //console.log(result)   // on verra l'URL
    // faire quelque chose avec les informations générées
  } catch (error) {
    //console.error(error)
    // réagir en cas d'erreur
  } finally {
    // instructions à faire quand l'appel est terminé ou quand l'appel a échoué
  }
};
```

## 18.3 Exercice 5 - Citation aléatoire

Dans la page d'ajout créée à l'exercice 4, récupérez une citation aléatoire avec l'API
[DummyJSON Quotes](https://dummyjson.com/docs/quotes), puis affichez la citation et son auteur.
Utilisez la route `https://dummyjson.com/quotes/random`.
