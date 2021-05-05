This guide will show how to deploy the backend and the frontend to our production environment.


## Deploying the Frontend
Netlify usually automatically deploys changes that come into main. If this is undesired behavior (because the backend does NOT automatically deploy). It can be turned off in build settings.

This section assumes you've already set up the "Meepanyar" app on Netlify

1. Our frontend is deployed on Netlify. Go to https://app.netlify.com/ and sign in to the `meepanyar` app.
2. Click "meepanyar" under the "Sites" section
![image](https://user-images.githubusercontent.com/35501399/117151698-2c873b80-ad6e-11eb-8bc9-dda72967880b.png)
3. Click the "Production Deploys" section
![image](https://user-images.githubusercontent.com/35501399/117151927-60faf780-ad6e-11eb-8849-7db069c3ccef.png)
4. Click the "Trigger Deploy --> Deploy Site"
![image](https://user-images.githubusercontent.com/35501399/117152068-8556d400-ad6e-11eb-9c92-d8d314e74fae.png)
5. You will be sent to a screen similar to this. You can watch your deploy occur.

Netlify's interface is really user-friendly. Feel free to go searching around on it. You can change environment variables under the "Deploy Settings".
