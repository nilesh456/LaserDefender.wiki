[SerializeField] GameObject enemyPrefab; (EnemySpwaner.cs)

// we have to create a enemy who arise in the enemy formation.
// now we have to create the instance of enemyPrefab using 
// then we need a position where the enemy would first apper.
// then a quantanion (rotation for enemyPrefab to load after one another).

in update method

        GameObject enemy = Instantiate(enemyPrefab, new Vector3(0, 0, 0), Quaternion.identity) as GameObject;      // what comes out of a instantiate is object not a gameobject 
                                                                                                                   // so here instantiate is returing the object which is also a gameobject 
                                                                                                                   
        enemy.transform.parent = transform;