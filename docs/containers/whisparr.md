---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32213" onclick="CopyToClipboard('tag32213');return false;" class="tag-decoration">v2</div><div id="tag13743" onclick="CopyToClipboard('tag13743');return false;" class="tag-decoration">v2-b7bb03d</div><div id="tag26576" onclick="CopyToClipboard('tag26576');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag11005" onclick="CopyToClipboard('tag11005');return false;" class="tag-decoration">v2-v2</div><div id="tag1414" onclick="CopyToClipboard('tag1414');return false;" class="tag-decoration">v2-v2.3</div><div id="tag25788" onclick="CopyToClipboard('tag25788');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/b7bb03db4649267de6c2d399ca8957f248d00161" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097445406" target="_blank">2026-11-28 02:18:49</a></td></tr>
<tr><td><div id="tag32217" onclick="CopyToClipboard('tag32217');return false;" class="tag-decoration">v2-develop</div><div id="tag754" onclick="CopyToClipboard('tag754');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag28609" onclick="CopyToClipboard('tag28609');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag8795" onclick="CopyToClipboard('tag8795');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag15487" onclick="CopyToClipboard('tag15487');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag23378" onclick="CopyToClipboard('tag23378');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag18084" onclick="CopyToClipboard('tag18084');return false;" class="tag-decoration">v3</div><div id="tag6252" onclick="CopyToClipboard('tag6252');return false;" class="tag-decoration">v3-4efa2a0</div><div id="tag24514" onclick="CopyToClipboard('tag24514');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag15172" onclick="CopyToClipboard('tag15172');return false;" class="tag-decoration">v3-v3</div><div id="tag14905" onclick="CopyToClipboard('tag14905');return false;" class="tag-decoration">v3-v3.6</div><div id="tag28258" onclick="CopyToClipboard('tag28258');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/4efa2a08c051d50660b605d8f43587536c4da7e8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814768567" target="_blank">2026-12-02 05:07:18</a></td></tr>
<tr><td><div id="tag10216" onclick="CopyToClipboard('tag10216');return false;" class="tag-decoration">v3-develop</div><div id="tag16842" onclick="CopyToClipboard('tag16842');return false;" class="tag-decoration">v3-develop-3a1007f</div><div id="tag25687" onclick="CopyToClipboard('tag25687');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag31225" onclick="CopyToClipboard('tag31225');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag10482" onclick="CopyToClipboard('tag10482');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag3862" onclick="CopyToClipboard('tag3862');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/3a1007f3461a2b63b0b97bec6f488d8b058a829f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097448317" target="_blank">2026-11-28 02:18:51</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
