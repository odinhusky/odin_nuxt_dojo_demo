<template>
  <div>
    <h2>About</h2>
    <p>
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Aliquam, ipsam
      voluptatibus unde explicabo fugit nisi repellendus dicta dolores amet
      neque iusto enim at reiciendis ea a minima autem suscipit magnam!
    </p>
    <p>
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Aliquam, ipsam
      voluptatibus unde explicabo fugit nisi repellendus dicta dolores amet
      neque iusto enim at reiciendis ea a minima autem suscipit magnam!
    </p>

    {{ data }}
  </div>
</template>

<script setup>
 // const { data } = await useFetch('/api/ninja?name=mario')
  // const { data } = await useFetch('/api/ninja?name=mario', {
  //   method: 'post',
  //   body: {age: 30}
  // })

  const { data } = await useFetch('/api/currency/GBP');
  console.log('!! currency data from About Page', data)
</script>

<style scoped>
</style>