## Working with Stencils

The jSX cranked out of the gltfjsx tool needs some massaging before it can work with stencils.

Actually, before you even export, know this : no spaces in material names. Use camelCase instead.

Once you're inside the JSX, you will need to move the material reference from the mesh to a separate `<meshStandardMaterial/>` element. So

```jsx
<mesh
  geometry={nodes.surface.geometry}
  material={materials.surfaceMat}
  position={[0, 0.06, 0]}
/>
```

becomes

```jsx
 <mesh geometry={nodes.surface.geometry} position={[0, 0.06, 0]} >
  <meshStandardMaterial map={materials.surfaceMat.map} />
</mesh>
```

Credit: All stencil knowhow thanks to [u/pfarnach](https://codesandbox.io/u/pfarnach) whose [demo](https://codesandbox.io/s/stencil-buffer-mfs5ws?file=/src/index.tsx) unlocked the whole thing.