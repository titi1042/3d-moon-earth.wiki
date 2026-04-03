Welcome to the 3d-moon-earth wiki!
from flask import Flask, render_template, jsonify
from datetime import datetime
import math

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/api/earth-data')
def get_earth_data():
    """获取地球实时数据"""
    now = datetime.utcnow()
    rotation = (now.hour * 15 + now.minute * 0.25) % 360
    
    return jsonify({
        'rotation': math.radians(rotation),
        'timestamp': now.isoformat(),
        'tilt': math.radians(23.5)
    })

@app.route('/api/moon-data')
def get_moon_data():
    """获取月球实时数据"""
    now = datetime.utcnow()
    days_since_epoch = (now - datetime(2000, 1, 1)).days
    moon_phase = (days_since_epoch % 29.5) / 29.5 * 2 * math.pi
    
    return jsonify({
        'phase': moon_phase,
        'orbital_position': moon_phase,
        'timestamp': now.isoformat(),
        'distance': 384400  # km
    })

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)