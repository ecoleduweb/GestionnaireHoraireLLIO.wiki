# Test Front-end 
## 1. Le cœur du système : Le Mocking de l'API
les requêtes vers le backend : **(`http://localhost:8080`)** sont interceptées.

**Structure des dossiers :**
* `playwrightTests/Helper/mockApi.ts` : Contient la classe `ApiMocker`. Il utilise `page.route` pour capturer les appels réseau et renvoyer des réponses JSON prédéfinies.
* `playwrightTests/Helper/Mocks/` : Contient les dictionnaires de fausses réponses (ex: `user.Mock.ts`, `activity.mock.ts`). Chaque mock définit une URL, une méthode HTTP, un code de statut HTTP et un payload JSON.

**Exemple d'un objet Mock (`checkAddProject`)  :**

```typescript
const apiMocker = new ApiMocker(page);
        await apiMocker.addMocks([
            projectMocks.getDetailedProjectsSuccess,
            userMocks.userMeSuccess,
            userMocks.getAllManagersSuccess,
            projectMocks.addProjectSuccess,
        ])
```
**Exemple d'un objet Mock dans helper (`activity.mock.ts`) :**
```typescript
export const activityMocks = {
  addActivitySuccess: {
    url: "/activity",
    method: "POST",
    response: {
      status: 201,
      json: {
        activity: { id: 1, name: "Tâche" },
        reponse: "L'activité a bien été ajoutée..."
      }
    }
  }
}
```

## 2. Simulation du Temps (Clock)
L'application étant un gestionnaire d'horaire, les tests dépendent fortement de la date du jour. Playwright permet de figer le temps du navigateur.
```typescript
await page.clock.install({ time: new Date("2025-03-22T08:00:00-04:00") });
```
Cela garantit que le rendu du calendrier (`FullCalendar`) sera toujours identique lors de l'exécution des tests.

## 3. Structure typique d'un test étape par étape
Chaque fichier de test (dans `playwrightTests/tests/`) suit un patron strict d'initialisation et d'Action/Assertion.

**Étape 1 : Le `beforeEach`**
Avant chaque test, on instancie l'intercepteur d'API, on charge les mocks nécessaires pour afficher la page, on fige le temps et on navigue vers l'URL.
```typescript
test.beforeEach(async ({ page }) => {
    const apiMocker = new ApiMocker(page);
    // 1. Injection des mocks de base
    await apiMocker.addMocks([
        userMocks.userMeSuccess,
        projectMocks.getDetailedProjectsSuccess
    ]).apply();

    // 2. Figer le temps
    await page.clock.install({ time: new Date('2025-03-22T08:00:00') });
    
    // 3. Navigation
    await page.goto('http://localhost:5002/projects');
    await page.waitForLoadState('networkidle');
});
```

**Étape 2 : Le test (Action et Vérification)**
On peut ajouter des mocks spécifiques au test en cours (ex: une réponse de succès lors d'une soumission de formulaire), puis interagir avec l'interface.
```typescript
test('Création de projet réussie', async ({ page }) => {
    const mocker = new ApiMocker(page);
    // Injection d'un mock spécifique à l'action
    await mocker.addMock(projectMocks.addProjectSuccess).apply();

    // Interaction utilisateur
    await page.getByTitle('Créer un nouveau projet').click();
    await page.locator('#project-uniqueId').fill('Nouveau Projet');
    await page.locator('#project-manager').selectOption('2'); 
    await page.getByText('Soumettre').click();

    // Assertion
    await expect(page.getByText('Nouveau Projet')).toBeVisible();
});
```

## 4. Lancement et Débogage

**Exécution :**
```bash
npm run test
```



# Test back-end


## 1.Tests d'intégration et httptest
L'API backend en Go est testée via des tests d'intégration. Les requêtes HTTP sont simulées en mémoire via le package standard `httptest` de Go, sans nécessiter de lancer un serveur HTTP réel.

### Structure des dossiers :
- **`API/tests/`** : Contient l'intégralité des tests d'intégration, divisés par actions (ex: `create_project_test.go`, `delete_activity_test.go`).
- **`API/tests/global_test.go`** : Fichier central gérant le Setup et Teardown global. Il initialise la connexion à la base de données de test, configure le routeur et exécute les migrations SQL.

### Exemple d'initialisation de requête HTTP :
```go
req, _ := http.NewRequest(http.MethodPost, "/projects", bytes.NewBuffer(payload))
req.Header.Set("Content-Type", "application/json")
req.Header.Set("Authorization", "Bearer "+token)
```
## 2. Structure typique d'un test étape par étape
Chaque fichier de test suit le motif architectural **Arrange, Act, Assert** (Préparer, Agir, Vérifier).

### Étape 1 : Préparation
On configure le routeur, on nettoie la base de données, on insère les prérequis et on génère un token JWT valide.

```go
func TestCreateProject(t *testing.T) {
    // 1. Initialisation (Routeur, DB)
    router := setupTestRouter()
    clearDatabaseTables() 
    
    // Création d'un utilisateur de test (Administrateur) et de son token
    user := createTestUser("admin@llio.ca", "Admin")
    token := generateTestJWT(user.ID)

    // Préparation du Payload JSON
    projectDTO := map[string]interface{}{
        "uniqueId": "PROJ-2026",
        "managerId": user.ID,
    }
    payload, _ := json.Marshal(projectDTO)
```

### Étape 2 : Le Test
On utilise `httptest.NewRecorder()` pour capturer la réponse (status code, body).

```go
    // 2. Action
    w := httptest.NewRecorder()
    req, _ := http.NewRequest(http.MethodPost, "/projects", bytes.NewBuffer(payload))
    req.Header.Set("Authorization", "Bearer "+token)
    
    // Injection de la requête simulée dans le routeur
    router.ServeHTTP(w, req)
```

### Étape 3 :Vérification de l'API et de la DB
On valide le code HTTP, le JSON retourné, et on vérifie directement en base de données.

```go
    // 3. Assertions HTTP
    assert.Equal(t, http.StatusCreated, w.Code)

    var response map[string]interface{}
    json.Unmarshal(w.Body.Bytes(), &response)
    assert.Equal(t, "PROJ-2026", response["uniqueId"])

    // 4. Vérification de la persistance en Base de Données
    var count int
    db.QueryRow("SELECT COUNT(*) FROM projects WHERE unique_id = 'PROJ-2026'").Scan(&count)
    assert.Equal(t, 1, count, "Le projet doit exister dans la base de données")
}
```
