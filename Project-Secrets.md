# GitHub Secrets
Since we're using **GitHub Actions** for CI/CD, using built-int **GitHub's** secret management utility to store sensitive information like log-in credentials is the most convenient and easy to use solution.
## Adding a secret
In order to add a secret, an Individual has to have **administrator rights** for the repository. **Secrets** tab is located in **Settings** menu. Created secrets can be then modified or deleted. There is no option to preview the value of the secret.
## Accessing a secret
Secrets can be accessed in **GitHub Actions** just like environmental variables:
`${{ secrets.NAME_OF_THE_SECRET }}`
Keep in mind, that trying to print a secret results in masking the value by **GitHub's Actions** environment.
Since **GitHub Actions** server is considered to be a trusted host environment, it is safe to pass secrets to dedicated file that can be read by the application, which is indeed what our solution implements.
 