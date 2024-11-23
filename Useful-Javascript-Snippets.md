# Output HyperNetX Array
```
UI.diagram.hypergraph.vertices.forEach((e, i) => {
	if(i === 0) e.label = '"HI"'
	else if(i === 1) e.label = '"LO"'
	else if(i === 2) e.label = '"VDD"'
	else if(i === 3) e.label = '"GND"'
	else if(i < UI.diagram.inputs.length + 4) e.label = '"' + String.fromCharCode(65 + i - 4) + '"'
	else if(i < UI.diagram.outputs.length + UI.diagram.inputs.length + 4) e.label = '"' + String.fromCharCode(90 + i - UI.diagram.outputs.length - UI.diagram.inputs.length - 4) + '"'
	else e.label = ''
})

UI.diagram.transistors.forEach((t,i) => {
	if(t.gate.label.length > 0) t.gate.label = t.gate.substring(0, t.gate.length-1)
	else t.gate.label = '"'
	if(t.source.label.length > 0) t.source.label = t.source.substring(0, t.source.length-1)
	else t.source.label = '"'
	if(t.drain.label.length > 0) t.drain.label = t.drain.substring(0, t.drain.length-1)
	else t.drain.label = '"'

	t.gate.label   += (t.isPmos ? 'P' : 'N') + i + 'G"'
	t.source.label += (t.isPmos ? 'P' : 'N') + i + 'S"'
	t.drain.label  += (t.isPmos ? 'P' : 'N') + i + 'D"'
})

str = ''
UI.diagram.hypergraph.hyperedges.forEach(e => {
	str += '['
	e.vertices.forEach(v => str += v.label + ',')
	str = str.substring(0,str.length - 1) + '],'
})

str = str.substring(0,str.length - 1)
console.log(str)
```