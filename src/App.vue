<template>
  <div class="calculator-container">
    <div class="calculator-card">
      <h1 class="title">Calculadora Aritmética</h1>
      
      <div class="form-container">
        <div class="input-group">
          <label class="label">Primeiro Número</label>
          <input
            type="number"
            v-model.number="num1"
            class="input-field"
            placeholder="Digite o primeiro número"
          />
        </div>

        <div class="input-group">
          <label class="label">Operação</label>
          <select v-model="operation" class="select-field">
            <option value="+">Adição (+)</option>
            <option value="-">Subtração (-)</option>
            <option value="*">Multiplicação (×)</option>
            <option value="/">Divisão (÷)</option>
          </select>
        </div>

        <div class="input-group">
          <label class="label">Segundo Número</label>
          <input
            type="number"
            v-model.number="num2"
            class="input-field"
            placeholder="Digite o segundo número"
          />
        </div>

        <div class="result-box">
          <label class="label">Resultado</label>
          <div class="result-value">
            {{ formattedResult }}
          </div>
        </div>
      </div>

      <div class="footer-text">
        O cálculo é atualizado automaticamente
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calculator',
  data() {
    return {
      num1: 0,
      num2: 0,
      operation: '+'
    }
  },
  computed: {
    result() {
      const n1 = parseFloat(this.num1) || 0;
      const n2 = parseFloat(this.num2) || 0;
      
      switch(this.operation) {
        case '+':
          return n1 + n2;
        case '-':
          return n1 - n2;
        case '*':
          return n1 * n2;
        case '/':
          return n2 !== 0 ? n1 / n2 : 'Erro: Divisão por zero';
        default:
          return 0;
      }
    },
    formattedResult() {
      return typeof this.result === 'number' 
        ? this.result.toFixed(2) 
        : this.result;
    }
  }
}
</script>

<style scoped>
.calculator-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #3b82f6 0%, #9333ea 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.calculator-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
  padding: 32px;
  width: 100%;
  max-width: 500px;
}

.title {
  font-size: 28px;
  font-weight: bold;
  text-align: center;
  margin-bottom: 32px;
  color: #1f2937;
}

.form-container {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.input-group {
  display: flex;
  flex-direction: column;
}

.label {
  font-size: 14px;
  font-weight: 500;
  color: #374151;
  margin-bottom: 8px;
}

.input-field,
.select-field {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid #d1d5db;
  border-radius: 8px;
  font-size: 18px;
  transition: border-color 0.3s;
}

.input-field:focus,
.select-field:focus {
  outline: none;
  border-color: #3b82f6;
}

.select-field {
  background: white;
  cursor: pointer;
}

.result-box {
  background: linear-gradient(135deg, #eff6ff 0%, #faf5ff 100%);
  border-radius: 8px;
  padding: 24px;
  border: 2px solid #bfdbfe;
}

.result-value {
  font-size: 36px;
  font-weight: bold;
  color: #2563eb;
  margin-top: 8px;
}

.footer-text {
  margin-top: 24px;
  text-align: center;
  font-size: 14px;
  color: #6b7280;
}
</style>