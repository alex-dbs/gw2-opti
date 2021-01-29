<template>
  <v-app>
    <v-card
        :loading="loading"
        class="mx-auto my-12"
        max-width="500"
        min-width="300"
    >
      <v-card-title>Optimiseur de dégâts</v-card-title>
      <v-card-text>
        <v-text-field
            label="Puissance"
            placeholder="Puissance"
            v-model="power"
            key="power"
            outlined
            type="number"
        />
        <v-text-field
            label="Précision"
            placeholder="Précision"
            v-model="accuracy"
            key="accuracy"
            outlined
            type="number"
        />
        <v-text-field
            label="Férocité"
            placeholder="Férocité"
            v-model="feroc"
            key="feroc"
            outlined
            type="number"
        />
        <label style="padding-left: 5px">Nombre de buff pouvoir</label>
        <v-slider
            v-model="might"
            max="25"
            min="0"
            thumb-size="20"
            thumb-label="always"
        ></v-slider>
        <v-text-field
            label="Bonus chance critique (%)"
            placeholder="Bonus chance critique (%)"
            v-model="bonusCrit"
            outlined
            type="number"
        />
        <v-text-field
            label="Bonus dégâts critiques (%)"
            placeholder="Bonus dégâts critiques (%)"
            v-model="bonusDmg"
            outlined
            type="number"
        />
      </v-card-text>
      <v-divider class="mx-4"></v-divider>
      <v-card-text>
        <v-simple-table>
          <tbody>
          <tr>
            <td>Chance critique</td>
            <td>{{ critChance.toFixed(3) }}%</td>
          </tr>
          <tr>
            <td>Dégâts critiques</td>
            <td>+{{ critDmg.toFixed(3) }}%</td>
          </tr>
          <tr>
            <td>Stats à augmenter</td>
            <td><b style="color: red">{{ toIncrease }}</b></td>
          </tr>
          </tbody>
        </v-simple-table>
      </v-card-text>
    </v-card>
  </v-app>
</template>

<script>

export default {
  name: 'App',

  components: {},

  data: () => ({
    power: 0,
    accuracy: 0,
    feroc: 0,
    bonusCrit: 0,
    bonusDmg: 0,
    might: 25
  }),

  computed: {
    critChance: function () {
      return critChance(this.accuracy, this.bonusCrit);
    },
    critDmg: function () {
      return critDmg(this.feroc, this.bonusDmg);
    },
    toIncrease: function () {
      let dmg = [];
      dmg.push(computeDmg(parseFloat(this.power) + 1 + this.might * 30, parseFloat(this.accuracy), parseFloat(this.feroc), this.bonusCrit, this.bonusDmg));
      dmg.push(computeDmg(parseFloat(this.power) + this.might * 30, parseFloat(this.accuracy) + 1, parseFloat(this.feroc), this.bonusCrit, this.bonusDmg));
      dmg.push(computeDmg(parseFloat(this.power) + this.might * 30, parseFloat(this.accuracy), parseFloat(this.feroc) + 1, this.bonusCrit, this.bonusDmg));

      let max = 0;
      dmg.forEach((value, index) => {
        if (dmg[max] <= value) {
          max = index;
        }
      });

      console.log(dmg);
      console.log(max);

      if (max === 0) {
        return "Puissance";
      } else if (max === 1) {
        return "Précision";
      } else if (max === 2) {
        return "Férocité";
      }

      return "Puissance";
    }
  }
};

function critChance(accuracy, critBonus) {
  if (accuracy == null || accuracy < 1000) {
    return 5;
  }
  let bonusCrit = critBonus;
  if (bonusCrit == null || isNaN(parseFloat(bonusCrit))) {
    bonusCrit = 0;
  }
  return ((accuracy - 1000) / 21) + 5 + parseFloat(bonusCrit);
}

function critDmg(feroc, critDmg) {
  if (feroc == null || feroc < 0) {
    return 150;
  }
  let bonusDmg = critDmg;
  if (bonusDmg == null || isNaN(parseFloat(bonusDmg))) {
    bonusDmg = 0;
  }
  return 150 + feroc / 15.00 + parseFloat(bonusDmg);
}

function computeDmg(power, accuracy, feroc, bonusCrit, bonusDmg) {
  return power * (1 + (0.05 + parseFloat(bonusCrit) / 100 + (accuracy - 1000) / 2100) * (0.5 + parseFloat(bonusDmg) / 100 + feroc / 1500));
}

</script>

<style>
.v-main {
  width: 600px;
  margin: auto;
  margin-top: 50px;
}

.form {
  width: 300px;
  margin: auto;
}

/* Chrome, Safari, Edge, Opera */
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

/* Firefox */
input[type=number] {
  -moz-appearance: textfield;
}

.v-text-field__details {
  display: none !important;
}
</style>