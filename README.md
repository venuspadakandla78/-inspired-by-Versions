# -inspired-by-Versions
qualification-dashboard


Inspired by PyQual.

Skills shown:

Python
XML parsing
Qualification reporting
Validation analytics

Tech:

Flask
FastAPI
Pandas



from concurrent.futures import ThreadPoolExecutor
import subprocess
import time

class QualificationRunner:

    def __init__(self, hosts):
        self.hosts = hosts

    def execute(self, host):

        cmd = f"ssh {host} 'uname -a'"

        result = subprocess.run(
            cmd,
            shell=True,
            capture_output=True,
            text=True
        )

        return {
            "host": host,
            "return_code": result.returncode,
            "output": result.stdout
        }

    def run(self):

        with ThreadPoolExecutor(max_workers=20) as executor:
            results = list(
                executor.map(
                    self.execute,
                    self.hosts
                )
            )

        return results


runner = QualificationRunner(
    ["node01", "node02", "node03"]
)

print(runner.run())
