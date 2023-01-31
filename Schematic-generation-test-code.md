	console.clear();
	let jj;
	nets = [];

	netlist = `{
	  "modules": {
		"resistor_divider": {
		  "ports": {`;

	for(let ii = 0; ii < diagram.inputNodes.length; ii++) {
	  let node = diagram.inputNodes[ii];
	  let jj;
	  
	  for(jj = 0; jj < nets.length; jj++) {
		if(diagram.getNet(node.cell).isIdentical(nets[jj])) {
		  break;
		}
	  }
	  
	  if(jj === nets.length) {
		nets.push(diagram.getNet(node.cell));
	  }
	  
	  netlist += `"${String.fromCharCode(65 + ii)}": {
			  "direction": "input",
			  "bits": [${jj + 1}]
			}`;
	  if(ii < diagram.inputNodes.length - 1 || diagram.outputNodes.length > 0) {
		netlist += ",";
	  }
	}

	for(let ii = 0; ii < diagram.outputNodes.length; ii++) {
	  let node = diagram.outputNodes[ii];
	  let jj;
	  
	  for(jj = 0; jj < nets.length; jj++) {
		if(diagram.getNet(node.cell).isIdentical(nets[jj])) {
		  break;
		}
	  }
	  
	  if(jj === nets.length) {
		nets.push(diagram.getNet(node.cell));
	  }
	  
	  netlist += `"${String.fromCharCode(89 - ii)}": {
			  "direction": "output",
			  "bits": [${jj + 1}]
			}`;
	  if(ii < diagram.outputNodes.length - 1) {
		netlist += ",";
	  }
	}

	netlist += `
		  },
		  "cells": {`;
	jj;
	for(jj = 0; jj < nets.length; jj++) {
	  if(diagram.vddNet.isIdentical(nets[jj])) {
		break;
	  }
	}

	if(jj === nets.length) {
	  nets.push(diagram.vddNet);
	}

	netlist += `
			"vdd": {
			  "type": "vcc",
			  "connections": {
				"A": [${jj + 1}]
			  },
			  "attributes": {
				"name":"VDD"
			  }
			},`;

	for(jj = 0; jj < nets.length; jj++) {
	  if(diagram.gndNet.isIdentical(nets[jj])) {
		break;
	  }
	}

	if(jj === nets.length) {
	  nets.push(diagram.gndNet);
	}

	  netlist += `
			"gnd": {
			  "type": "gnd",
			  "connections": {
				"A": [${jj + 1}]
			  },
			  "attributes": {
				"name":"GND"
			  }
			},`

	checked = new Set();
	function getDistance(transistor, rail) {
	  checked.add(transistor);
	  let term1Iterator = transistor.cell.term1.nodes.values();
	  let term2Iterator = transistor.cell.term2.nodes.values();
	  
	  let min1 = Infinity;
	  for(let node = term1Iterator.next(); !node.done; node = term1Iterator.next()) {
		node = node.value;

		if(checked.has(node)) {
		  continue;
		}

		if(node === rail) {
		  min1 = 1;
		  break;
		}
		
		if(node.isTransistor()) {
		  min1 = Math.min(min1, getDistance(node, rail) + 1);
		}
	  }
	  
	  let min2 = Infinity;
	  for(let node = term2Iterator.next(); !node.done; node = term2Iterator.next()) {
		node = node.value;

		if(checked.has(node)) {
		  continue;
		}

		if(node === rail) {
		  min2 = 1;
		  break;
		}
		
		if(node.isTransistor()) {
		  min2 = Math.min(min2, getDistance(node, rail));
		}
	  }
	  
	  if((rail === diagram.vddNode) && (min1 > min2) || (rail === diagram.gndNode) && (min1 < min2)) {
		let temp = transistor.term1Index;
		transistor.term1Index = transistor.term2Index;
		transistor.term2Index = temp;
	  }
	  
	  checked.delete(transistor);
	  transistor.minDistance = Math.min(min1, min2);
	  return transistor.minDistance;
	}

	nmos = [];
	pmos = [];
	for(let ii = 0; ii < diagram.graph.nodes.length; ii++) {
	  let node = diagram.graph.nodes[ii];
	  
	  if(node.isNmos) {
		nmos.push(node);
	  } else if(node.isPmos) {
		pmos.push(node)
	  } else {
		continue;
	  }
	  
	  let jj, term1Index, term2Index, gateIndex;
	  
	  for(jj = 0; jj < nets.length; jj++) {
		if(node.cell.term1.isIdentical(nets[jj])) {
		  break;
		}
	  }
	  
	  if(jj === nets.length) {
		nets.push(node.cell.term1);
	  }
	  
	  node.term1Index = jj;
	  
	  for(jj = 0; jj < nets.length; jj++) {
		if(node.cell.term2.isIdentical(nets[jj])) {
		  break;
		}
	  }
	  
	  if(jj === nets.length) {
		nets.push(node.cell.term2);
	  }
	  
	  node.term2Index = jj;
	  
	  for(jj = 0; jj < nets.length; jj++) {
		if(node.cell.gate.isIdentical(nets[jj])) {
		  break;
		}
	  }
	  
	  if(jj === nets.length) {
		nets.push(node.cell.gate);
	  }
	  
	  node.gateIndex = jj;
	  
	  getDistance(node, node.isPmos ? diagram.vddNode : diagram.gndNode);
	  checked = new Set();
	  
	  netlist += `
			"Q${nmos.length + pmos.length}": {
			  "type": "q_${node.isNmos ? "npn" : "pnp"}",
			  "port_directions": {
				"C": "input",
				"B": "input",
				"E": "output"
			  },
			  "connections": {
				"C": [${node.term1Index + 1}],
				"B": [${node.gateIndex + 1}],
				"E": [${node.term2Index + 1}]
			  }
			}`;
	  if(nmos.length + pmos.length < diagram.nmos.size + diagram.pmos.size) {
		netlist += ",";
	  }
	}

	netlist += `
		  }
		}
	  }
	}`;

	console.log("1");
	console.log(netlist);
	console.log("2");