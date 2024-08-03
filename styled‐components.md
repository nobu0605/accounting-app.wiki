If we use Next.js + app router, we have to set StyledComponentsRegistry in root layout.tsx.<br>
Otherwise, styles are not applied properly when the first rendering.<br>
https://nextjs.org/docs/app/building-your-application/styling/css-in-js#styled-components