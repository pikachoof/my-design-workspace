<template>
    <body>
        <div class="form-container">
            <form class="form-components-container">
                    <p>Sign to my newsletter:</p>
                    <div>
                    <label for="name">Name:</label>
                    <input id="name" type="text" placeholder="John"/>
                    </div>
                    <div>
                    <label for="surname">Surname:</label>
                    <input id="surname" type="text" placeholder="Doe"/>
                    </div>
                    <div>
                    <label for="email">Email:</label>
                    <input id="email" type="email" placeholder="example@gmail.com" />
                    </div>

                    <input type="submit" value="Submit"/>
            </form>
        </div>
    </body>
</template>

<style lang="css" scoped>
    body {
        font-family: 'Inter', sans-serif;
        font-size: 20px;
    }

    div {
        display: flex;
        flex-direction: column;
    }

    .form-container {
        background-color: oklch(98.5% 0.002 247.839);
        padding: 32px;
        border-radius: 16px;
        width: 300px;
        height: 350px;
    }

    .form-components-container {
        display: flex;
        flex-direction: column;
        gap: 16px;
        flex: 1;
    }

    label {
        font-size: 16px;
        text-align: left;
    }

    input {
        border-style: solid;
    }

    input[type="text"],
    input[type="email"] {
        border-radius: 10px;
        border-color: oklch(92.8% 0.006 264.531);
        min-height: 30px;
        justify-content: center;
        padding-top: 6px;
        padding-bottom: 6px;
        padding-left: 8px;
        font-size: 14px;
    }

    input[type="submit"] {
        border: none;
        border-radius: 10px;
        padding: 12px;
        margin-top: auto;
        background-color: oklch(62.3% 0.214 259.815);
        color: white;
        font-size: 18px;
    }

    input:focus{
        outline-color: oklch(62.3% 0.214 259.815);
    }
</style>