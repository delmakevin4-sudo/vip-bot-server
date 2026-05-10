const express = require("express")

const app = express()

app.use(express.json())

app.get("/", (req, res) => {
res.send("Serveur actif ✅")
})

app.post("/webhook", (req, res) => {

console.log("Webhook reçu")

console.log(req.body)

res.send("OK")

})

app.listen(3000, () => {
console.log("Serveur lancé")
})
