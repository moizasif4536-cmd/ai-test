from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/process', methods=['POST'])
def process_prompt():
    """
    Backend API endpoint that receives a prompt and returns AI response
    """
    try:
        data = request.json
        prompt = data.get('prompt', '')
        
        if not prompt:
            return jsonify({'error': 'No prompt provided'}), 400
        
        # Simple AI processing (replace with your actual AI logic)
        response = f"Processed: {prompt.upper()}"
        
        return jsonify({
            'success': True,
            'original_prompt': prompt,
            'ai_response': response
        }), 200
        
    except Exception as e:
        return jsonify({'error': str(e)}), 500

if __name__ == '__main__':
    app.run(debug=True, port=5000)
