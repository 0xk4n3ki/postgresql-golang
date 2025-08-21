## PostgreSQL with Go (pq + database/sql)

This project is a minimal example of using **PostgreSQL** with **Golang**.

### DB connection

```go
url := "postgres://" + username + ":" + password + "@localhost:5432/gopgtest?sslmode=disable"

db, err := sql.Open("postgres", url)
if err != nil {
    log.Fatal(err)
}
defer db.Close()
```

### Schema

```go
func createProductTable(db *sql.DB) {
	query := `CREATE TABLE IF NOT EXISTS products (
		id SERIAL PRIMARY KEY,
		name VARCHAR(100) NOT NULL,
		price NUMERIC(6,2) NOT NULL,
		available BOOLEAN,
		created_at timestamp DEFAULT NOW()
	)`
	_, err := db.Exec(query)
	if err != nil {
		log.Fatal(err)
	}
}
```

### Insert

```go
func insertProduct(db *sql.DB, product Product) int {
	query := `INSERT INTO products (name, price, available)
		VALUES ($1, $2, $3) RETURNING id`

	var pk int
	err := db.QueryRow(query, product.Name, product.Price, product.Available).Scan(&pk)
	if err != nil {
		log.Fatal(err)
	}

	return pk
}
```

### get single Item

```go
func getItem(db *sql.DB, id int) (string, bool, float64) {
	var name string
	var available bool
	var price float64

	query := "SELECT name, available, price FROM products WHERE id=$1"
	err := db.QueryRow(query, id).Scan(&name, &available, &price)
	if err != nil {
		if err == sql.ErrNoRows {
			log.Fatalf("no rows found with ID: %d\n", id)
		}
		log.Fatal(err)
	}

	return name, available, price
}
```

### Get multiple rows

```go
func getItems(db *sql.DB) []Product {
	data := []Product{}
	rows, err := db.Query("SELECT name, available, price FROM products")
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()

	for rows.Next() {
		tmp := Product{}
		err := rows.Scan(&tmp.Name, &tmp.Available, &tmp.Price)
		if err != nil {
			log.Fatal(err)
		}
		data = append(data, tmp)
	}

	if err := rows.Err(); err != nil {
		log.Fatal(err)
	}

	return data
}
```

### Update

```go
func updateItem(db *sql.DB, field string, value string, id int) {
	query := fmt.Sprintf("UPDATE products SET %s = $1 WHERE id = $2", field)
	_, err := db.Exec(query, value, id)
	if err != nil {
		log.Fatal(err)
	}
}
```