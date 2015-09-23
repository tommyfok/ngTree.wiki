```javascript
function flatten (tree, pid, idKey, pidKey, childKey) {
	var result = [],
		idKey = idKey || 'id',
		pidKey = pidKey || 'pid',
		childKey = childKey || 'child';
	for (var i = 0, l = tree.length; i < l; i++) {
		(function (j) {
			var obj = {}, key, src = tree[j];
			for (key in src) {
				if (key !== childKey) {
					obj[key] = src[key];
				}
			}
			obj[pidKey] = typeof pid !== 'undefined' ? pid : null;
			result.push(obj);
			if (src[childKey] && src[childKey].length) {
				result = result.concat(flatten(src[childKey], src[idKey]));
			}
		})(i);
	}
	return result;
}

function tree (nodes, pid, idKey, pidKey, childKey) {
	var pid = pid || null,
		idKey = idKey || 'id',
		pidKey = pidKey || 'pid',
		childKey = childKey || 'child',
		result = [], i = -1, l = nodes.length;
	while (++i < l) {
		(function (j) {
			var node = nodes[j];
			if (node[pidKey] === pid) {
				result.push(nodes.splice(j, 1)[0]);
				i--;
				l--;
			}
		})(i);
	}
	for (i = 0, l = result.length; i < l; i++) {
		(function (j) {
			if (nodes.length > 0) {
				var node = result[j],
					childs = tree(nodes, node[idKey], idKey, pidKey, childKey);
				if (childs.length) {
					node[childKey] = childs;
				}
			}
		})(i);
	}
	return result;
}

// TEST
var data = [{"id":1,"text":"1","child":[{"id":4,"text":"4"},{"id":5,"text":"5"}]},{"id":2,"text":"2"},{"id":3,"text":"3"}];
var _flat, _tree;
console.log(_flat = flatten(data));
console.log(_tree = tree(_flat));
```