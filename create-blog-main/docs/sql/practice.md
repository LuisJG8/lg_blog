[Download the following dataset:] (https://www.kaggle.com/datasets/jaimevalerogithub-stared-repos-with-photos)


## Question 1
### Return all the rows in the language column

<details>
<summary>Click to show solution</summary>
```sql
SELECT language
FROM TopStaredRepositories;
```
</details>

## Question 2
### Return all the rows on the language column where the number_of_star is greater than 10,000

<details>
<summary>Click to show solution</summary>

```sql
SELECT language
FROM TopStaredRepositories
WHERE number_of_stars > 10000;
```

</details>

## Question 3
### Return all the rows on the language column where the number_of_start is greater than 10,000, and how often each programming language appears on the dataset

<details>
<summary>Click to show solution</summary>

```sql
SELECT language, COUNT(*)
FROM TopStaredRepositories
WHERE number_of_stars > 10000
GROUP BY language;
```

</details>

## Question 4
### Return all the rows on the language column where the number_of_start is greater than 10,000, and the how often each programming language appears on the dataset, and also what programming languages have more than 50 repos 

<details>
<summary>Click to show solution</summary>

```sql
SELECT language, COUNT(*)
FROM TopStaredRepositories
WHERE number_of_stars > 10000
GROUP BY language
HAVING COUNT(language) > 50;
```

</details>

## Question 5
### Return all the rows on the language column where the number_of_start is greater than 10,000, and the how often each programming language appears on the dataset, and also what programming languages have more than 50 repos, order by language alphabetically 

<details>
<summary>Click to show solution</summary>

```sql
SELECT language, COUNT(*) AS the_count
FROM TopStaredRepositories
WHERE number_of_stars > 10000
GROUP BY language
HAVING COUNT(language) > 50
ORDER BY the_count;
```

</details>

## Question 6
### Only print the first row of the output of the previous query

<details>
<summary>Click to show solution</summary>

```sql
SELECT language, COUNT(*) AS the_count
FROM TopStaredRepositories
WHERE number_of_stars > 10000
GROUP BY language
HAVING COUNT(language) > 50
ORDER BY the_count
LIMIT 1;
```

</details>